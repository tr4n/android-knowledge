# 14. Fivetran & Airbyte - Nạp dữ liệu

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#271** (`Mid-level`) — Sự khác biệt chính giữa Fivetran và Airbyte về mô hình triển khai là gì?
- **#272** (`Mid-level`) — Connector trong bối cảnh của Fivetran hoặc Airbyte là gì?
- **#273** (`Mid-level`) — Sự khác biệt giữa đồng bộ Full Refresh và Incremental là gì?
- **#274** (`Mid-level`) — CDC (Change Data Capture) là gì và tại sao nó được sử dụng trong các công cụ ingestion?
- **#275** (`Mid-level`) — Ưu điểm chính nào CDC mang lại so với đồng bộ tăng dần dựa trên timestamp?
- **#276** (`Mid-level`) — Trong Airbyte, sự khác biệt giữa các chế độ Append và Overwrite cho đích là gì?
- **#277** (`Mid-level`) — Fivetran xử lý schema evolution như thế nào khi một cột mới được thêm vào nguồn?
- **#278** (`Mid-level`) — Custom connector trong Airbyte là gì và làm thế nào để tạo nó?
- **#279** (`Mid-level`) — Vai trò của cột _fivetran_synced được Fivetran thêm vào các bảng đích là gì?
- **#280** (`Mid-level`) — Trong Airbyte, chế độ đồng bộ Deduped + History là gì?
- **#281** (`Mid-level`) — Làm thế nào để giám sát đồng bộ Fivetran và được cảnh báo khi thất bại?
- **#282** (`Mid-level`) — Fivetran Transformations là gì và nó tích hợp với dbt như thế nào?
- **#283** (`Mid-level`) — Khi nào nên ưu tiên đồng bộ Full Refresh hơn là Incremental?
- **#284** (`Mid-level`) — Airbyte xử lý lỗi và retry trong quá trình đồng bộ như thế nào?
- **#285** (`Mid-level`) — Vai trò của cursor field trong đồng bộ tăng dần của Airbyte là gì?
- **#286** (`Mid-level`) — Làm thế nào để cấu hình CDC với PostgreSQL trong Fivetran hoặc Airbyte?
- **#287** (`Mid-level`) — Sự khác biệt giữa các đích được Fivetran và Airbyte hỗ trợ là gì?
- **#288** (`Mid-level`) — Normalization trong Airbyte là gì và khi nào nên sử dụng?
- **#289** (`Mid-level`) — Fivetran tính phí dịch vụ như thế nào và tác động đến kiến trúc pipeline là gì?
- **#290** (`Mid-level`) — Làm thế nào để xử lý dữ liệu nhạy cảm (PII) trong quá trình ingestion với Fivetran hoặc Airbyte?

---

## Câu hỏi & Câu trả lời nhanh

### #271. Sự khác biệt chính giữa Fivetran và Airbyte về mô hình triển khai là gì?
**Mức độ:** `Mid-level`

Fivetran là giải pháp SaaS được quản lý hoàn toàn, nơi hạ tầng được Fivetran quản lý, trong khi Airbyte cung cấp mô hình open-source self-hosted bên cạnh dịch vụ cloud. Airbyte cho phép triển khai giải pháp trên hạ tầng của riêng bạn (Docker, Kubernetes), cung cấp khả năng kiểm soát tốt hơn về dữ liệu và chi phí, trong khi Fivetran đơn giản hóa vận hành bằng cách quản lý toàn bộ bảo trì.

### #272. Connector trong bối cảnh của Fivetran hoặc Airbyte là gì?
**Mức độ:** `Mid-level`

Connector là một thành phần được cấu hình sẵn để trích xuất dữ liệu từ một nguồn cụ thể (cơ sở dữ liệu, API, SaaS) đến một điểm đích (data warehouse, data lake). Mỗi connector xử lý xác thực, phân trang, xử lý lỗi và ánh xạ schema cho một nguồn nhất định, tránh phải viết mã tích hợp tùy chỉnh.

### #273. Sự khác biệt giữa đồng bộ Full Refresh và Incremental là gì?
**Mức độ:** `Mid-level`

Full Refresh trích xuất toàn bộ dữ liệu từ nguồn tại mỗi lần đồng bộ và thay thế dữ liệu hiện có ở đích. Incremental chỉ chuyển dữ liệu mới hoặc các thay đổi kể từ lần đồng bộ cuối, sử dụng cursor (timestamp, ID tự tăng). Incremental hiệu quả hơn về thời gian, chi phí và tải trên nguồn.

### #274. CDC (Change Data Capture) là gì và tại sao nó được sử dụng trong các công cụ ingestion?
**Mức độ:** `Mid-level`

CDC là một kỹ thuật ghi nhận các thay đổi (INSERT, UPDATE, DELETE) trong cơ sở dữ liệu nguồn gần như theo thời gian thực, thường thông qua transaction log (WAL cho PostgreSQL, binlog cho MySQL). Nó cho phép đồng bộ tăng dần hiệu quả mà không cần truy vấn toàn bộ bảng, giảm tải trên nguồn và cho phép ghi nhận xóa.

### #275. Ưu điểm chính nào CDC mang lại so với đồng bộ tăng dần dựa trên timestamp?
**Mức độ:** `Mid-level`

CDC ghi nhận các thao tác xóa (DELETE) dữ liệu, điều không thể với đồng bộ chỉ dựa trên timestamp updated_at. Với timestamp, nếu một hàng bị xóa khỏi nguồn, nó sẽ không bao giờ được phát hiện vì không còn hàng để so sánh. CDC đọc transaction log có chứa các thao tác DELETE một cách rõ ràng.

### #276. Trong Airbyte, sự khác biệt giữa các chế độ Append và Overwrite cho đích là gì?
**Mức độ:** `Mid-level`

Chế độ Append thêm dữ liệu mới vào bảng đích mà không sửa đổi dữ liệu hiện có, tạo lịch sử của tất cả các lần đồng bộ. Chế độ Overwrite xóa dữ liệu hiện có trước rồi tải dữ liệu mới, thay thế hoàn toàn nội dung bảng. Append hữu ích cho việc kiểm toán, Overwrite để có snapshot cập nhật.

### #277. Fivetran xử lý schema evolution như thế nào khi một cột mới được thêm vào nguồn?
**Mức độ:** `Mid-level`

Fivetran tự động phát hiện các cột mới trong nguồn và thêm chúng vào bảng đích trong lần đồng bộ tiếp theo. Tính năng schema drift này lan truyền các thay đổi schema mà không cần can thiệp thủ công. Có thể cấu hình cảnh báo để được thông báo về các thay đổi schema và chặn các sửa đổi nhất định nếu cần.

### #278. Custom connector trong Airbyte là gì và làm thế nào để tạo nó?
**Mức độ:** `Mid-level`

Custom connector trong Airbyte cho phép tích hợp các nguồn hoặc đích không được hỗ trợ sẵn. Airbyte cung cấp CDK (Connector Development Kit) bằng Python và Low-Code CDK dựa trên YAML để tạo connector. Connector được đóng gói dưới dạng Docker image tuân thủ giao thức Airbyte, cho phép thêm nó vào instance Airbyte như bất kỳ connector nào khác.

### #279. Vai trò của cột _fivetran_synced được Fivetran thêm vào các bảng đích là gì?
**Mức độ:** `Mid-level`

_fivetran_synced chứa timestamp UTC cho biết khi nào mỗi hàng được đồng bộ đến đích. Nó cho phép theo dõi lịch sử đồng bộ, gỡ lỗi các vấn đề dữ liệu và lọc dữ liệu theo ngày tải. Fivetran cũng thêm _fivetran_deleted để đánh dấu các hàng đã xóa (soft delete) với CDC.

### #280. Trong Airbyte, chế độ đồng bộ Deduped + History là gì?
**Mức độ:** `Mid-level`

Chế độ Deduped + History trong Airbyte duy trì hai biểu diễn dữ liệu: một bảng đã loại bỏ trùng lặp chỉ chứa phiên bản mới nhất của mỗi bản ghi (dựa trên khóa chính), và một bảng raw/history giữ toàn bộ lịch sử của tất cả các phiên bản. Điều này cung cấp cả trạng thái hiện tại sạch sẽ và khả năng theo dõi lịch sử sửa đổi.

### #281. Làm thế nào để giám sát đồng bộ Fivetran và được cảnh báo khi thất bại?
**Mức độ:** `Mid-level`

Fivetran cung cấp nhiều tùy chọn giám sát: dashboard tích hợp với lịch sử sync và trạng thái, webhook để thông báo cho các hệ thống bên ngoài, tích hợp gốc với Slack, PagerDuty và email cho cảnh báo, và REST API để truy vấn trạng thái theo cách lập trình. Log chi tiết giúp chẩn đoán lỗi đồng bộ.

### #282. Fivetran Transformations là gì và nó tích hợp với dbt như thế nào?
**Mức độ:** `Mid-level`

Fivetran Transformations cho phép chạy biến đổi SQL trực tiếp sau khi tải dữ liệu. Nó cung cấp tích hợp gốc với dbt: Fivetran có thể tự động kích hoạt job dbt Cloud hoặc dbt Core sau mỗi lần đồng bộ thành công. Điều này giữ cho các mô hình dbt cập nhật mà không cần orchestrator bên ngoài, tạo ra một pipeline ELT hoàn chỉnh.

### #283. Khi nào nên ưu tiên đồng bộ Full Refresh hơn là Incremental?
**Mức độ:** `Mid-level`

Full Refresh được ưu tiên khi nguồn không có cột đáng tin cậy để theo dõi tăng dần (không có updated_at hoặc khóa tự tăng), khi bảng nguồn nhỏ và chi phí sao chép mọi thứ là không đáng kể, khi muốn đảm bảo tính nhất quán hoàn hảo mà không có rủi ro dữ liệu bị thiếu, hoặc trong lần đồng bộ lại ban đầu sau lỗi.

### #284. Airbyte xử lý lỗi và retry trong quá trình đồng bộ như thế nào?
**Mức độ:** `Mid-level`

Airbyte triển khai cơ chế retry tự động với backoff theo cấp số nhân cho các lỗi tạm thời (timeout, rate limiting). Khi thất bại dứt khoát, đồng bộ được đánh dấu là failed và log chi tiết có sẵn để chẩn đoán. Airbyte cũng hỗ trợ tiếp tục từ state đã lưu cuối cùng cho các sync tăng dần, tránh phải bắt đầu lại từ đầu.

### #285. Vai trò của cursor field trong đồng bộ tăng dần của Airbyte là gì?
**Mức độ:** `Mid-level`

Cursor field là cột được Airbyte sử dụng để xác định dữ liệu nào là mới hoặc đã sửa đổi kể từ lần đồng bộ cuối. Thường là timestamp (updated_at, created_at) hoặc ID tự tăng, cột này phải tăng đơn điệu. Airbyte lưu trữ giá trị cursor cuối cùng và chỉ truy xuất các hàng có giá trị cao hơn trong lần đồng bộ tiếp theo.

### #286. Làm thế nào để cấu hình CDC với PostgreSQL trong Fivetran hoặc Airbyte?
**Mức độ:** `Mid-level`

Để bật PostgreSQL CDC, phải cấu hình replication logic: đặt wal_level=logical trong postgresql.conf, tạo replication slot và publication cho các bảng liên quan, và đảm bảo người dùng có quyền REPLICATION. Connector sau đó đọc các thay đổi từ Write-Ahead Log (WAL) qua giao thức replication logic.

### #287. Sự khác biệt giữa các đích được Fivetran và Airbyte hỗ trợ là gì?
**Mức độ:** `Mid-level`

Fivetran tập trung chủ yếu vào các data warehouse cloud lớn (Snowflake, BigQuery, Redshift, Databricks) với các đích được tối ưu hóa cao. Airbyte hỗ trợ phạm vi đích rộng hơn bao gồm cơ sở dữ liệu quan hệ, NoSQL, data lake và file cục bộ nhờ mô hình open-source. Cả hai liên tục phát triển với các connector mới.

### #288. Normalization trong Airbyte là gì và khi nào nên sử dụng?
**Mức độ:** `Mid-level`

Normalization của Airbyte là một quy trình tùy chọn biến đổi dữ liệu JSON thô được trích xuất thành các bảng quan hệ có cấu trúc với các cột có kiểu. Nó chuẩn hóa các đối tượng lồng nhau và mảng thành các bảng riêng biệt với mối quan hệ. Hữu ích khi đích là data warehouse quan hệ và dữ liệu nguồn chứa cấu trúc JSON phức tạp.

### #289. Fivetran tính phí dịch vụ như thế nào và tác động đến kiến trúc pipeline là gì?
**Mức độ:** `Mid-level`

Fivetran sử dụng mô hình tính phí dựa trên Monthly Active Rows (MAR): số hàng duy nhất được đồng bộ mỗi tháng. Điều này ảnh hưởng đến kiến trúc vì khuyến nghị lọc dữ liệu không cần thiết tại nguồn, tránh Full Refresh trên các bảng lớn và cấu hình đúng cách sync tăng dần để giảm thiểu chi phí. Re-sync toàn bộ có thể tăng đáng kể hóa đơn.

### #290. Làm thế nào để xử lý dữ liệu nhạy cảm (PII) trong quá trình ingestion với Fivetran hoặc Airbyte?
**Mức độ:** `Mid-level`

Có một số chiến lược để bảo vệ PII: chặn một số cột/bảng ở cấp connector (column blocking), sử dụng các biến đổi sau khi tải để hash hoặc che giấu dữ liệu nhạy cảm, cấu hình mã hóa trong quá trình truyền và khi lưu trữ, và đảm bảo thông tin xác thực được lưu trữ an toàn. Airbyte self-hosted cung cấp khả năng kiểm soát hoàn toàn đối với hạ tầng và truyền dữ liệu.
