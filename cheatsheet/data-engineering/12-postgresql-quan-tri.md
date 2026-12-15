# 12. PostgreSQL - Quản trị

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#231** (`Mid-level`) — Tệp cấu hình PostgreSQL nào chứa các tham số chính của máy chủ như shared_buffers và work_mem?
- **#232** (`Mid-level`) — Tham số PostgreSQL nào xác định lượng bộ nhớ chia sẻ được sử dụng để cache dữ liệu?
- **#233** (`Mid-level`) — Sự khác biệt chính giữa streaming replication và logical replication trong PostgreSQL là gì?
- **#234** (`Mid-level`) — Loại chỉ mục PostgreSQL nào phù hợp nhất cho tìm kiếm full-text và cột JSONB?
- **#235** (`Mid-level`) — Trong trường hợp nào chỉ mục BRIN (Block Range Index) đặc biệt hiệu quả?
- **#236** (`Mid-level`) — Mục đích chính của lệnh VACUUM trong PostgreSQL là gì?
- **#237** (`Mid-level`) — Sự khác biệt giữa VACUUM và VACUUM FULL là gì?
- **#238** (`Mid-level`) — Lệnh EXPLAIN ANALYZE cho phép phân tích những gì trong PostgreSQL?
- **#239** (`Mid-level`) — Trong kế hoạch thực thi PostgreSQL, 'Seq Scan' nghĩa là gì và khi nào thường được chọn?
- **#240** (`Mid-level`) — Extension PostgreSQL nào thêm khả năng địa lý nâng cao?
- **#241** (`Mid-level`) — Lệnh nào nên được sử dụng để tạo bản sao lưu logic của cơ sở dữ liệu PostgreSQL ở định dạng SQL?
- **#242** (`Mid-level`) — Khi nào nên sử dụng pg_basebackup thay vì pg_dump để sao lưu PostgreSQL?
- **#243** (`Mid-level`) — Loại chỉ mục PostgreSQL nào được khuyến nghị cho dữ liệu địa lý và tìm kiếm gần kề?
- **#244** (`Mid-level`) — Làm thế nào để xác định các truy vấn chậm nhất trong PostgreSQL?
- **#245** (`Mid-level`) — Tham số nào kiểm soát việc PostgreSQL sử dụng replication đồng bộ hay bất đồng bộ?
- **#246** (`Mid-level`) — Làm thế nào để cấu hình PostgreSQL để kích hoạt autovacuum và lợi ích của nó là gì?
- **#247** (`Mid-level`) — Vai trò của tham số wal_level là gì và giá trị nào được yêu cầu cho logical replication?
- **#248** (`Mid-level`) — Làm thế nào để tạo chỉ mục partial trong PostgreSQL và khi nào hữu ích?
- **#249** (`Mid-level`) — Công cụ PostgreSQL nào khôi phục bản sao lưu được tạo bởi pg_dump ở định dạng custom hoặc directory?
- **#250** (`Mid-level`) — Làm thế nào để chẩn đoán 'bloat' (phồng to) của bảng và chỉ mục trong PostgreSQL?

---

## Câu hỏi & Câu trả lời nhanh

### #231. Tệp cấu hình PostgreSQL nào chứa các tham số chính của máy chủ như shared_buffers và work_mem?
**Mức độ:** `Mid-level`

Tệp postgresql.conf chứa các tham số cấu hình máy chủ PostgreSQL chính, bao gồm phân bổ bộ nhớ (shared_buffers, work_mem), cài đặt kết nối, ghi log và tối ưu hóa hiệu suất. Tệp này được đọc khi khởi động máy chủ và một số tham số yêu cầu khởi động lại hoàn toàn để có hiệu lực.

### #232. Tham số PostgreSQL nào xác định lượng bộ nhớ chia sẻ được sử dụng để cache dữ liệu?
**Mức độ:** `Mid-level`

shared_buffers xác định lượng bộ nhớ mà PostgreSQL sử dụng để cache dữ liệu. Tham số này rất quan trọng đối với hiệu suất vì nó quyết định kích thước buffer pool được chia sẻ giữa tất cả các kết nối. Khuyến nghị điển hình là đặt nó từ 25% đến 40% tổng RAM máy chủ cho một máy chủ chuyên dụng PostgreSQL.

### #233. Sự khác biệt chính giữa streaming replication và logical replication trong PostgreSQL là gì?
**Mức độ:** `Mid-level`

Streaming replication truyền các thay đổi ở cấp WAL (Write-Ahead Log) ở định dạng nhị phân, tạo bản sao chính xác của cơ sở dữ liệu chính. Logical replication giải mã các thay đổi thành các thao tác SQL logic, cho phép sao chép có chọn lọc các bảng cụ thể và chuyển đổi dữ liệu trong quá trình replication. Logical replication cung cấp nhiều linh hoạt hơn nhưng với chi phí cao hơn một chút.

### #234. Loại chỉ mục PostgreSQL nào phù hợp nhất cho tìm kiếm full-text và cột JSONB?
**Mức độ:** `Mid-level`

GIN (Generalized Inverted Index) được tối ưu hóa cho các giá trị chứa nhiều phần tử, chẳng hạn như mảng, JSONB và vector tìm kiếm full-text (tsvector). GIN tạo một mục chỉ mục cho mỗi phần tử trong nội dung, làm cho tìm kiếm containment rất hiệu quả. Đối với JSONB, GIN cho phép truy vấn nhanh với các toán tử @>, ?, ?| và ?&.

### #235. Trong trường hợp nào chỉ mục BRIN (Block Range Index) đặc biệt hiệu quả?
**Mức độ:** `Mid-level`

BRIN rất hiệu quả cho các bảng lớn nơi dữ liệu được sắp xếp vật lý theo cột được lập chỉ mục, chẳng hạn như bảng log với timestamp tuần tự. BRIN chỉ lưu trữ thông tin tóm tắt (min/max) cho mỗi khối trang, làm cho nó cực kỳ nhỏ gọn (thường nhỏ hơn 1000 lần so với B-tree) nhưng kém chính xác hơn. Nó lý tưởng cho các cột tăng đơn điệu trong các bảng có hàng triệu hàng.

### #236. Mục đích chính của lệnh VACUUM trong PostgreSQL là gì?
**Mức độ:** `Mid-level`

VACUUM thu hồi không gian đĩa bị chiếm bởi các tuple chết (các hàng bị xóa hoặc phiên bản cũ của các hàng đã cập nhật) và cập nhật thống kê được sử dụng bởi planner. PostgreSQL sử dụng MVCC (Multi-Version Concurrency Control) giữ các phiên bản hàng cũ cho các giao dịch đang diễn ra. Không có VACUUM thường xuyên, các bảng và chỉ mục phình to với dữ liệu lỗi thời, làm giảm hiệu suất.

### #237. Sự khác biệt giữa VACUUM và VACUUM FULL là gì?
**Mức độ:** `Mid-level`

VACUUM tiêu chuẩn đánh dấu không gian tuple chết là có thể tái sử dụng mà không khóa bảng, cho phép các thao tác đồng thời. VACUUM FULL viết lại toàn bộ bảng để nén dữ liệu, trả lại không gian đĩa cho hệ điều hành, nhưng yêu cầu khóa độc quyền chặn tất cả các thao tác khác. Đối với các bảng có bloat đáng kể, VACUUM FULL có thể giảm kích thước đáng kể nhưng gây gián đoạn dịch vụ.

### #238. Lệnh EXPLAIN ANALYZE cho phép phân tích những gì trong PostgreSQL?
**Mức độ:** `Mid-level`

EXPLAIN ANALYZE thực sự thực thi truy vấn và hiển thị kế hoạch thực thi với thời gian thực, số hàng đã xử lý và thống kê chi tiết cho mỗi thao tác. Không giống như EXPLAIN đơn thuần chỉ hiển thị kế hoạch ước tính, ANALYZE cho phép so sánh các ước tính của planner với thực tế, xác định các vấn đề như ước tính cardinality kém hoặc các thao tác đắt đỏ bất ngờ.

### #239. Trong kế hoạch thực thi PostgreSQL, 'Seq Scan' nghĩa là gì và khi nào thường được chọn?
**Mức độ:** `Mid-level`

Seq Scan (Sequential Scan) đọc tuần tự tất cả các hàng của một bảng từ đầu đến cuối. Planner chọn loại scan này khi cần đọc một tỷ lệ lớn các hàng, khi không có chỉ mục thích hợp tồn tại, hoặc khi bảng đủ nhỏ để scan tuần tự nhanh hơn truy cập ngẫu nhiên qua chỉ mục. Đối với bảng nhỏ, Seq Scan thường hiệu quả hơn Index Scan.

### #240. Extension PostgreSQL nào thêm khả năng địa lý nâng cao?
**Mức độ:** `Mid-level`

PostGIS là extension chính cho khả năng địa lý trong PostgreSQL. Nó thêm các kiểu dữ liệu geometry và geography, hàng trăm hàm không gian (ST_Distance, ST_Contains, ST_Intersects), hỗ trợ chỉ mục GiST cho các truy vấn không gian hiệu quả và tuân thủ các tiêu chuẩn OGC. PostGIS được sử dụng trong nhiều hệ thống bản đồ và phân tích địa lý.

### #241. Lệnh nào nên được sử dụng để tạo bản sao lưu logic của cơ sở dữ liệu PostgreSQL ở định dạng SQL?
**Mức độ:** `Mid-level`

pg_dump tạo bản sao lưu logic của cơ sở dữ liệu bằng cách xuất schema và dữ liệu dưới dạng lệnh SQL hoặc ở định dạng archive tùy chỉnh. Bản sao lưu này có thể chuyển giữa các phiên bản PostgreSQL khác nhau và cho phép khôi phục có chọn lọc các đối tượng cụ thể. Theo mặc định, pg_dump tạo ra một tệp văn bản SQL, nhưng các định dạng -Fc (custom) và -Fd (directory) được khuyến nghị cho các cơ sở dữ liệu lớn.

### #242. Khi nào nên sử dụng pg_basebackup thay vì pg_dump để sao lưu PostgreSQL?
**Mức độ:** `Mid-level`

pg_basebackup tạo bản sao nhị phân chính xác của toàn bộ cluster PostgreSQL, bao gồm tất cả các tệp dữ liệu. Phương pháp này cần thiết để thiết lập máy chủ streaming replication, để sao lưu nhanh các cơ sở dữ liệu rất lớn (thời gian không phụ thuộc vào kích thước dữ liệu) và cho Point-in-Time Recovery (PITR) kết hợp với lưu trữ WAL. pg_dump vẫn được ưa chuộng cho các bản sao lưu có thể chuyển đổi và khôi phục có chọn lọc.

### #243. Loại chỉ mục PostgreSQL nào được khuyến nghị cho dữ liệu địa lý và tìm kiếm gần kề?
**Mức độ:** `Mid-level`

GiST (Generalized Search Tree) là chỉ mục được khuyến nghị cho dữ liệu địa lý vì nó hỗ trợ hiệu quả các thao tác containment, intersection và proximity. GiST có thể lập chỉ mục các cấu trúc phức tạp như geometries, ranges và dữ liệu tìm kiếm full-text. Đối với PostGIS, GiST cho phép truy vấn không gian nhanh với các toán tử như ST_Contains, ST_Within và ST_DWithin.

### #244. Làm thế nào để xác định các truy vấn chậm nhất trong PostgreSQL?
**Mức độ:** `Mid-level`

Extension pg_stat_statements thu thập thống kê thực thi cho tất cả các truy vấn được chuẩn hóa, bao gồm tổng thời gian, số lần gọi và thống kê I/O. Bằng cách kích hoạt extension này và truy vấn view của nó, có thể xác định các truy vấn tiêu thụ tổng thời gian nhiều nhất. Kết hợp với log_min_duration_statement trong postgresql.conf để ghi log các truy vấn chậm, cách tiếp cận này cho phép phân tích hiệu suất toàn diện.

### #245. Tham số nào kiểm soát việc PostgreSQL sử dụng replication đồng bộ hay bất đồng bộ?
**Mức độ:** `Mid-level`

synchronous_standby_names xác định danh sách các máy chủ standby phải xác nhận nhận WAL trước khi commit được coi là hoàn thành trên máy chủ chính. Khi tham số này trống (mặc định), replication là bất đồng bộ. Trong chế độ đồng bộ, máy chủ chính chờ xác nhận từ standby, đảm bảo độ bền nhưng thêm độ trễ. Cú pháp hỗ trợ các cấu hình như FIRST 1 (standby1, standby2) cho failover tự động.

### #246. Làm thế nào để cấu hình PostgreSQL để kích hoạt autovacuum và lợi ích của nó là gì?
**Mức độ:** `Mid-level`

Autovacuum được kích hoạt mặc định thông qua tham số autovacuum = on. Nó tự động khởi chạy các tiến trình VACUUM và ANALYZE trên các bảng vượt quá ngưỡng sửa đổi nhất định. Lợi ích bao gồm thu hồi liên tục không gian tuple chết, cập nhật thống kê tự động và ngăn ngừa transaction ID wraparound. Ngưỡng có thể được điều chỉnh với autovacuum_vacuum_threshold và autovacuum_vacuum_scale_factor.

### #247. Vai trò của tham số wal_level là gì và giá trị nào được yêu cầu cho logical replication?
**Mức độ:** `Mid-level`

wal_level kiểm soát lượng thông tin được ghi vào Write-Ahead Logs. Giá trị minimal ghi vừa đủ cho crash recovery. replica (mặc định từ PostgreSQL 9.6) thêm thông tin cần thiết cho streaming replication và lưu trữ WAL. logical thêm thông tin giải mã logic cần thiết cho logical replication, cho phép chuyển đổi các thay đổi nhị phân thành các thao tác SQL.

### #248. Làm thế nào để tạo chỉ mục partial trong PostgreSQL và khi nào hữu ích?
**Mức độ:** `Mid-level`

Chỉ mục partial được tạo bằng CREATE INDEX ... WHERE condition. Nó chỉ lập chỉ mục các hàng thỏa mãn điều kiện, giảm kích thước chỉ mục và chi phí bảo trì. Các trường hợp sử dụng điển hình: chỉ lập chỉ mục các đơn đặt hàng chưa giao (status != 'delivered'), người dùng đang hoạt động (active = true), hoặc các bản ghi gần đây. Chỉ mục partial chỉ được sử dụng khi điều kiện truy vấn khớp hoặc bao hàm điều kiện chỉ mục.

### #249. Công cụ PostgreSQL nào khôi phục bản sao lưu được tạo bởi pg_dump ở định dạng custom hoặc directory?
**Mức độ:** `Mid-level`

pg_restore là công cụ đồng hành với pg_dump để khôi phục các bản sao lưu ở định dạng custom (-Fc), directory (-Fd) hoặc tar (-Ft). Không giống như psql chỉ có thể thực thi các tệp SQL văn bản, pg_restore cho phép khôi phục song song với -j để tăng tốc quá trình, khôi phục có chọn lọc các bảng hoặc schema cụ thể, và tạo script SQL mà không thực thi bằng --schema-only hoặc --data-only.

### #250. Làm thế nào để chẩn đoán 'bloat' (phồng to) của bảng và chỉ mục trong PostgreSQL?
**Mức độ:** `Mid-level`

Bloat có thể được chẩn đoán bằng extension pgstattuple cung cấp các hàm như pgstattuple() cho bảng và pgstatindex() cho chỉ mục, hiển thị tỷ lệ không gian chết. Ngoài ra, so sánh kích thước bảng thực tế (pg_total_relation_size) với kích thước dữ liệu sống ước tính (thông qua pg_stat_user_tables.n_live_tup). Tỷ lệ bloat cao (>20%) cho thấy VACUUM FULL hoặc pg_repack có thể cần thiết.
