# 28. Data Architecture hiện đại

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#551** (`Senior`) — Sự khác biệt cơ bản giữa Data Lake và Data Warehouse là gì?
- **#552** (`Senior`) — Lợi thế chính của kiến trúc Lakehouse so với các kiến trúc Data Lake và Data Warehouse riêng biệt là gì?
- **#553** (`Senior`) — Định dạng bảng mở nào cho phép các giao dịch ACID trên Data Lake?
- **#554** (`Senior`) — Nguyên tắc cơ bản của Data Mesh là gì?
- **#555** (`Senior`) — Data Contract trong bối cảnh Data Mesh là gì?
- **#556** (`Senior`) — Vai trò của Schema Registry trong kiến trúc dữ liệu là gì?
- **#557** (`Senior`) — Sự khác biệt giữa khả năng tương thích backward và forward trong Schema Registry là gì?
- **#558** (`Senior`) — ADR (Architecture Decision Record) là gì và tại sao sử dụng nó?
- **#559** (`Senior`) — Vai trò của Data Catalog trong kiến trúc dữ liệu là gì?
- **#560** (`Senior`) — Data lineage là gì và tại sao nó quan trọng đối với quản trị?
- **#561** (`Senior`) — Bốn nguyên tắc cơ bản của Data Mesh theo Zhamak Dehghani là gì?
- **#562** (`Senior`) — Trong kiến trúc medallion (Bronze/Silver/Gold), lớp Silver tương ứng với điều gì?
- **#563** (`Senior`) — Avro mang lại lợi thế gì so với JSON cho việc serialization dữ liệu trong data pipeline?
- **#564** (`Senior`) — Sự khác biệt giữa Protobuf và Avro cho serialization dữ liệu là gì?
- **#565** (`Senior`) — Federated Computational Governance trong bối cảnh Data Mesh là gì?
- **#566** (`Senior`) — Data Product khác với một dataset đơn giản như thế nào trong cách tiếp cận Data Mesh?
- **#567** (`Senior`) — Trong trường hợp nào nên ưu tiên kiến trúc Data Warehouse truyền thống hơn Data Lakehouse?
- **#568** (`Senior`) — Vai trò của time travel trong các định dạng bảng Lakehouse như Delta Lake hoặc Iceberg là gì?
- **#569** (`Senior`) — Self-serve data platform là gì và nó nên cung cấp những dịch vụ nào?
- **#570** (`Senior`) — Lợi ích của việc sử dụng các định dạng tệp dạng cột như Parquet trong Data Lake là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #551. Sự khác biệt cơ bản giữa Data Lake và Data Warehouse là gì?
**Mức độ:** `Senior`

Data Lake lưu trữ dữ liệu ở định dạng gốc (raw) với schema được áp dụng khi đọc (schema-on-read), cho phép tính linh hoạt cao trong khám phá. Data Warehouse áp đặt schema có cấu trúc khi ghi (schema-on-write) với dữ liệu đã được biến đổi và tối ưu hóa cho analytics. Data Lake ưu tiên tính linh hoạt và lưu trữ quy mô lớn với chi phí thấp, trong khi Data Warehouse ưu tiên hiệu suất truy vấn và chất lượng dữ liệu.

### #552. Lợi thế chính của kiến trúc Lakehouse so với các kiến trúc Data Lake và Data Warehouse riêng biệt là gì?
**Mức độ:** `Senior`

Kiến trúc Lakehouse kết hợp những điểm tốt nhất của cả hai thế giới: lưu trữ linh hoạt và tiết kiệm chi phí của Data Lake với khả năng ACID, hiệu suất truy vấn và quản trị của Data Warehouse. Điều này loại bỏ trùng lặp dữ liệu giữa các hệ thống, giảm chi phí và độ phức tạp đồng bộ hóa, đồng thời cho phép workload BI và ML trên cùng một nền tảng bằng cách sử dụng các định dạng mở như Delta Lake, Iceberg hoặc Hudi.

### #553. Định dạng bảng mở nào cho phép các giao dịch ACID trên Data Lake?
**Mức độ:** `Senior`

Delta Lake, Apache Iceberg và Apache Hudi là ba định dạng bảng mở chính cho phép các giao dịch ACID trên Data Lake. Delta Lake, được phát triển bởi Databricks, sử dụng transaction log để đảm bảo tính nguyên tử và nhất quán. Iceberg, do Netflix tạo ra, cung cấp quản lý phân vùng nâng cao và schema evolution. Hudi, được phát triển bởi Uber, vượt trội trong các kịch bản upsert và CDC. Các định dạng này biến đổi lưu trữ đối tượng đơn giản thành Lakehouse với các đảm bảo giao dịch.

### #554. Nguyên tắc cơ bản của Data Mesh là gì?
**Mức độ:** `Senior`

Data Mesh là một cách tiếp cận phi tập trung đối với kiến trúc dữ liệu, coi dữ liệu như một sản phẩm và phân phối quyền sở hữu cho các domain teams. Bốn nguyên tắc chính là: domain ownership, data as a product, self-serve data platform và federated computational governance. Điều này tương phản với cách tiếp cận tập trung truyền thống nơi một đội dữ liệu trung tâm quản lý tất cả các pipeline.

### #555. Data Contract trong bối cảnh Data Mesh là gì?
**Mức độ:** `Senior`

Data Contract là một thỏa thuận chính thức giữa nhà sản xuất và người tiêu dùng dữ liệu định nghĩa schema, chất lượng, tần suất cập nhật, SLA và các quy tắc tiến hóa dữ liệu. Nó đóng vai trò như một hợp đồng giao diện cho phép các đội làm việc độc lập đồng thời đảm bảo khả năng tương tác. Một Data Contract thường bao gồm schema (Avro, Protobuf), các ràng buộc chất lượng (nullability, tính duy nhất), SLA (độ tươi, khả dụng) và các chính sách phiên bản.

### #556. Vai trò của Schema Registry trong kiến trúc dữ liệu là gì?
**Mức độ:** `Senior`

Schema Registry là một dịch vụ tập trung lưu trữ và quản lý các phiên bản schema dữ liệu (Avro, Protobuf, JSON Schema). Nó đảm bảo khả năng tương thích giữa nhà sản xuất và người tiêu dùng trong quá trình tiến hóa schema bằng cách thực thi các quy tắc tương thích (backward, forward, full). Điều này cho phép các đội phát triển schema mà không làm hỏng các consumer hiện có. Confluent Schema Registry cho Kafka và Google Cloud Pub/Sub Schema Registry là các ví dụ phổ biến.

### #557. Sự khác biệt giữa khả năng tương thích backward và forward trong Schema Registry là gì?
**Mức độ:** `Senior`

Khả năng tương thích backward đảm bảo rằng người tiêu dùng mới có thể đọc dữ liệu được tạo ra với schema cũ (thêm trường có giá trị mặc định, xóa trường tùy chọn). Khả năng tương thích forward đảm bảo rằng người tiêu dùng cũ có thể đọc dữ liệu được tạo ra với schema mới (xóa trường có giá trị mặc định, thêm trường tùy chọn). Khả năng tương thích full kết hợp cả hai, cho phép tiến hóa schema hai chiều an toàn.

### #558. ADR (Architecture Decision Record) là gì và tại sao sử dụng nó?
**Mức độ:** `Senior`

ADR là một tài liệu ghi lại một quyết định kiến trúc quan trọng, bối cảnh của nó, các tùy chọn được xem xét và hậu quả của quyết định được đưa ra. Nó bảo tồn lý do đằng sau các lựa chọn kỹ thuật (tại sao BigQuery thay vì Snowflake, tại sao Airflow thay vì Dagster). ADR tạo điều kiện cho việc onboarding thành viên mới, ngăn việc xem xét lại cùng các quyết định và ghi lại các trade-off được chấp nhận. Một ADR điển hình bao gồm: tiêu đề, trạng thái, bối cảnh, quyết định, hậu quả.

### #559. Vai trò của Data Catalog trong kiến trúc dữ liệu là gì?
**Mức độ:** `Senior`

Data Catalog là một danh mục tập trung cho phép khám phá, hiểu và quản trị tài sản dữ liệu của tổ chức. Nó chứa metadata kỹ thuật (schema, kiểu, phân vùng), metadata kinh doanh (mô tả, chủ sở hữu, phân loại) và cho phép tìm kiếm và duyệt qua các dataset. Các công cụ như Google Data Catalog, Apache Atlas, Alation hoặc DataHub tạo điều kiện cho khả năng khám phá dữ liệu và hỗ trợ quản trị bằng cách ghi lại lineage, chất lượng và quyền truy cập.

### #560. Data lineage là gì và tại sao nó quan trọng đối với quản trị?
**Mức độ:** `Senior`

Data lineage theo dõi nguồn gốc, các biến đổi và đích đến của dữ liệu trong suốt vòng đời của nó. Nó trả lời: dữ liệu này đến từ đâu, các biến đổi nào đã được áp dụng và ai tiêu thụ nó. Lineage rất cần thiết cho phân tích tác động (dashboard nào sẽ bị ảnh hưởng nếu tôi sửa đổi bảng này), gỡ lỗi (tại sao chỉ số này thay đổi), tuân thủ (chứng minh nguồn gốc dữ liệu cho GDPR) và độ tin cậy (hiểu cách dữ liệu được tính toán).

### #561. Bốn nguyên tắc cơ bản của Data Mesh theo Zhamak Dehghani là gì?
**Mức độ:** `Senior`

Bốn nguyên tắc của Data Mesh là: 1) Domain ownership (quyền sở hữu phi tập trung theo lĩnh vực kinh doanh), 2) Data as a Product (dữ liệu được xử lý như sản phẩm với SLA, tài liệu, chất lượng), 3) Self-serve Data Platform (cơ sở hạ tầng tự phục vụ cho các đội domain), 4) Federated Computational Governance (quản trị liên bang với các tiêu chuẩn toàn cầu được áp dụng cục bộ). Những nguyên tắc này nhằm giải quyết các vấn đề về khả năng mở rộng của kiến trúc dữ liệu tập trung.

### #562. Trong kiến trúc medallion (Bronze/Silver/Gold), lớp Silver tương ứng với điều gì?
**Mức độ:** `Senior`

Lớp Silver chứa dữ liệu đã được làm sạch, chuẩn hóa và loại bỏ trùng lặp. Dữ liệu thô từ lớp Bronze được biến đổi để sửa lỗi, chuẩn hóa định dạng (ngày tháng, tiền tệ), áp dụng các quy tắc chất lượng và loại bỏ trùng lặp bản ghi. Lớp Silver thường được mô hình hóa thành conformed tables (conformed dimensions) nhưng chưa được tổng hợp. Nó đóng vai trò là nguồn cho các biến đổi nghiệp vụ trong lớp Gold và có thể được sử dụng cho phân tích thăm dò.

### #563. Avro mang lại lợi thế gì so với JSON cho việc serialization dữ liệu trong data pipeline?
**Mức độ:** `Senior`

Avro cung cấp một số lợi thế so với JSON: định dạng nhị phân nhỏ gọn giảm lưu trữ và băng thông, schema được nhúng trong tệp đảm bảo khả năng tương thích, schema evolution xuất sắc với các quy tắc tương thích, và hiệu suất serialization/deserialization tốt hơn. Schema Avro được định nghĩa trong JSON và lưu trữ cùng với dữ liệu, cho phép đọc mà không cần biết schema trước. Avro là định dạng được khuyến nghị cho Kafka và các hệ thống streaming.

### #564. Sự khác biệt giữa Protobuf và Avro cho serialization dữ liệu là gì?
**Mức độ:** `Senior`

Protobuf (Protocol Buffers) sử dụng các định danh số cho field và yêu cầu tạo mã từ tệp .proto, cung cấp hiệu suất tuyệt vời và khả năng tương thích mạnh. Avro lưu trữ schema cùng với dữ liệu (self-describing) và không yêu cầu tạo mã, ưu tiên tính linh hoạt động. Protobuf được ưa chuộng cho các API gRPC và giao tiếp giữa các dịch vụ, trong khi Avro nổi bật trong data pipeline và Kafka nhờ schema evolution nguyên bản và tích hợp Schema Registry.

### #565. Federated Computational Governance trong bối cảnh Data Mesh là gì?
**Mức độ:** `Senior`

Quản trị liên bang là mô hình trong đó các tiêu chuẩn và chính sách toàn cầu được định nghĩa tập trung nhưng được áp dụng tự động và cục bộ bởi từng domain team. Khác với quản trị tập trung nơi một đội xác thực thủ công mọi thay đổi, quản trị liên bang sử dụng các chính sách được mã hóa (policy as code) được thực thi tự động qua nền tảng self-service. Điều này duy trì khả năng tương tác và tuân thủ trong khi vẫn bảo toàn quyền tự chủ của domain teams.

### #566. Data Product khác với một dataset đơn giản như thế nào trong cách tiếp cận Data Mesh?
**Mức độ:** `Senior`

Data Product là một dataset được làm phong phú với các đặc điểm sản phẩm: chủ sở hữu được xác định (product owner), tài liệu đầy đủ, SLA chất lượng và khả dụng, giao diện ổn định cho người tiêu dùng (Data Contract), số liệu sử dụng và tiến hóa được quản lý. Khác với một dataset đơn giản chỉ là một trích xuất kỹ thuật, một Data Product được thiết kế để có thể khám phá, hiểu được, đáng tin cậy và tự chủ. Domain team chịu trách nhiệm cho toàn bộ vòng đời của nó.

### #567. Trong trường hợp nào nên ưu tiên kiến trúc Data Warehouse truyền thống hơn Data Lakehouse?
**Mức độ:** `Senior`

Một Data Warehouse truyền thống vẫn còn liên quan khi: nhu cầu chủ yếu là BI/reporting với các truy vấn SQL phức tạp, quản trị và chất lượng dữ liệu là quan trọng (tài chính, quy định), khối lượng dữ liệu vừa phải và ngân sách cho phép chi phí lưu trữ có cấu trúc, hoặc khi tổ chức đã có chuyên môn mạnh về DWH hiện có. Lakehouse được ưu tiên cho workload ML, dữ liệu bán cấu trúc khối lượng lớn, hoặc khi kết hợp BI và data science trên cùng một nền tảng.

### #568. Vai trò của time travel trong các định dạng bảng Lakehouse như Delta Lake hoặc Iceberg là gì?
**Mức độ:** `Senior`

Time travel cho phép truy vấn dữ liệu tại một thời điểm cụ thể trong quá khứ (point-in-time queries) hoặc khôi phục phiên bản trước của một bảng. Delta Lake và Iceberg duy trì lịch sử phiên bản qua transaction log của chúng. Điều này cho phép: gỡ lỗi (so sánh dữ liệu trước/sau một biến đổi), tuân thủ (truy cập dữ liệu như nó đã từng ở một ngày nhất định), rollback (hoàn tác một thay đổi không chính xác) và tính tái tạo (thực hiện lại một phân tích với dữ liệu lịch sử chính xác).

### #569. Self-serve data platform là gì và nó nên cung cấp những dịch vụ nào?
**Mức độ:** `Senior`

Self-serve data platform là cơ sở hạ tầng cho phép domain teams tạo, triển khai và vận hành data products của họ một cách tự chủ, mà không phụ thuộc vào một đội dữ liệu trung tâm. Nó phải cung cấp: provisioning tự động cơ sở hạ tầng (storage, compute), templates và blueprints cho pipelines, khả năng quan sát (monitoring, alerting, lineage), bảo mật và quản trị tích hợp (IAM, encryption) và một data catalog cho khả năng khám phá. Mục tiêu là giảm xung đột nhận thức và kỹ thuật cho domain teams.

### #570. Lợi ích của việc sử dụng các định dạng tệp dạng cột như Parquet trong Data Lake là gì?
**Mức độ:** `Senior`

Các định dạng dạng cột như Parquet lưu trữ dữ liệu theo cột thay vì theo hàng, cung cấp một số lợi thế cho phân tích: nén hiệu quả (các giá trị tương tự được nhóm lại), đọc chọn lọc các cột cần thiết (column pruning) giảm I/O, predicate pushdown cho phép lọc ở cấp lưu trữ, và thống kê được nhúng (min/max) để bỏ qua các tệp không liên quan. Parquet lý tưởng cho các truy vấn phân tích tổng hợp một vài cột trên khối lượng dữ liệu lớn.
