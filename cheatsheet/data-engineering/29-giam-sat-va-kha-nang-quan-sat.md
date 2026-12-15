# 29. Giám sát và Khả năng quan sát

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#571** (`Senior`) — Structured logging trong bối cảnh data pipeline là gì?
- **#572** (`Senior`) — Sự khác biệt giữa SLI (Service Level Indicator) và SLO (Service Level Objective) là gì?
- **#573** (`Senior`) — Expectation trong Great Expectations là gì?
- **#574** (`Senior`) — Vai trò chính của Soda trong một data pipeline là gì?
- **#575** (`Senior`) — Runbook trong bối cảnh quản lý sự cố dữ liệu là gì?
- **#576** (`Senior`) — Số liệu nào đo lường độ tươi của dữ liệu trong một data warehouse?
- **#577** (`Senior`) — Khi debug dữ liệu thiếu trong pipeline, bước đầu tiên được khuyến nghị là gì?
- **#578** (`Senior`) — Làm thế nào để chẩn đoán sự bùng nổ chi phí BigQuery?
- **#579** (`Senior`) — Postmortem trong bối cảnh sự cố pipeline là gì?
- **#580** (`Senior`) — Sự khác biệt giữa số liệu và log trong observability là gì?
- **#581** (`Senior`) — Làm thế nào để cấu hình cảnh báo hiệu quả cho một Airflow DAG quan trọng?
- **#582** (`Senior`) — Trong Great Expectations, Checkpoint là gì?
- **#583** (`Senior`) — Chiến lược nào nên được áp dụng để tránh alert fatigue trong hệ thống giám sát?
- **#584** (`Senior`) — Soda phát hiện các bất thường về khối lượng dữ liệu như thế nào?
- **#585** (`Senior`) — MTTR là gì và tại sao nó là một số liệu quan trọng đối với các nhóm dữ liệu?
- **#586** (`Senior`) — Làm thế nào để tích hợp Great Expectations vào một pipeline dbt?
- **#587** (`Senior`) — Phương pháp tốt nhất để cấu trúc log trong một pipeline PySpark là gì?
- **#588** (`Senior`) — Làm thế nào để phát hiện schema drift trong một pipeline ingestion?
- **#589** (`Senior`) — Trong một sự cố production, mục tiêu chính của giai đoạn giảm thiểu là gì?
- **#590** (`Senior`) — Phương pháp nào nên áp dụng để giám sát chất lượng dữ liệu trong môi trường streaming?

---

## Câu hỏi & Câu trả lời nhanh

### #571. Structured logging trong bối cảnh data pipeline là gì?
**Mức độ:** `Senior`

Structured logging có nghĩa là phát log ở định dạng có thể phân tích cú pháp (JSON, key-value) thay vì văn bản tự do. Điều này cho phép dễ dàng lọc, tìm kiếm và tổng hợp log trong các công cụ như Cloud Logging, Elasticsearch hoặc Datadog. Trong một data pipeline, điều này giúp debug dễ dàng hơn nhiều bằng cách cho phép lọc theo DAG, task_id, run_id hoặc bất kỳ ngữ cảnh nghiệp vụ nào.

### #572. Sự khác biệt giữa SLI (Service Level Indicator) và SLO (Service Level Objective) là gì?
**Mức độ:** `Senior`

SLI là một số liệu có thể đo lường định lượng một khía cạnh chất lượng dịch vụ (ví dụ: tỷ lệ thành công của job, độ trễ pipeline). SLO là mục tiêu được xác định trên số liệu đó (ví dụ: 99.5% job phải thành công). SLA là cam kết hợp đồng với khách hàng dựa trên SLO nội bộ. Hệ thống phân cấp này cho phép giám sát độ tin cậy một cách khách quan và kích hoạt cảnh báo trước khi vi phạm SLA.

### #573. Expectation trong Great Expectations là gì?
**Mức độ:** `Senior`

Expectation là một khẳng định khai báo về dữ liệu, như expect_column_values_to_not_be_null hoặc expect_column_values_to_be_between. Great Expectations tự động tạo tài liệu và kết quả xác thực có thể thực thi. Các Expectation này được nhóm thành các Suite định nghĩa hợp đồng chất lượng hoàn chỉnh cho một dataset.

### #574. Vai trò chính của Soda trong một data pipeline là gì?
**Mức độ:** `Senior`

Soda là một công cụ chất lượng dữ liệu cho phép định nghĩa các kiểm tra khai báo trong YAML (SodaCL) và thực thi chúng đối với các nguồn dữ liệu khác nhau. Nó phát hiện các bất thường, dữ liệu thiếu, schema drift và vi phạm quy tắc nghiệp vụ. Soda có thể tích hợp vào Airflow, dbt hoặc CI/CD để xác thực dữ liệu ở mỗi giai đoạn pipeline.

### #575. Runbook trong bối cảnh quản lý sự cố dữ liệu là gì?
**Mức độ:** `Senior`

Runbook là một tài liệu vận hành mô tả các bước cần làm theo để chẩn đoán và giải quyết một sự cố cụ thể. Nó thường chứa các triệu chứng, nguyên nhân có thể, lệnh chẩn đoán, các bước giải quyết và liên hệ leo thang. Một runbook tốt giảm MTTR (Mean Time To Resolution) bằng cách hướng dẫn kỹ sư on-call đến giải quyết nhanh chóng.

### #576. Số liệu nào đo lường độ tươi của dữ liệu trong một data warehouse?
**Mức độ:** `Senior`

Độ tươi dữ liệu (hoặc độ trễ dữ liệu) đo lường độ trễ giữa thời điểm dữ liệu được tạo ra tại nguồn và thời điểm có sẵn trong warehouse. Nó thường được tính bằng chênh lệch giữa timestamp hiện tại và max(updated_at) của bảng. Đây là một SLI quan trọng vì dữ liệu cũ có thể dẫn đến các quyết định kinh doanh kém.

### #577. Khi debug dữ liệu thiếu trong pipeline, bước đầu tiên được khuyến nghị là gì?
**Mức độ:** `Senior`

Kiểm tra xem nguồn có thực sự phát ra dữ liệu hay không là bước đầu tiên vì sự cố có thể đến từ upstream. Sau đó, kiểm tra log ingestion, rồi truy vết luồng qua từng phép biến đổi. Cách tiếp cận có hệ thống này tránh lãng phí thời gian tìm kiếm trong thành phần sai. Các công cụ lineage tạo điều kiện cho việc truy vết này bằng cách hiển thị luồng dữ liệu đầy đủ.

### #578. Làm thế nào để chẩn đoán sự bùng nổ chi phí BigQuery?
**Mức độ:** `Senior`

Truy vấn INFORMATION_SCHEMA.JOBS cho phép xem các truy vấn được thực thi, số byte được quét và người dùng. Chi phí BigQuery chủ yếu liên quan đến số byte được quét, vì vậy chúng tôi tìm các truy vấn quét nhiều dữ liệu. Các nguyên nhân phổ biến là: SELECT * trên các bảng lớn, thiếu partitioning/clustering hoặc truy vấn trong các vòng lặp trong script. View audit_log cũng cung cấp lịch sử chi tiết.

### #579. Postmortem trong bối cảnh sự cố pipeline là gì?
**Mức độ:** `Senior`

Postmortem là một phân tích hồi cứu không đổ lỗi về một sự cố nhằm hiểu điều gì đã xảy ra, tại sao, và làm thế nào để ngăn chặn tái diễn. Nó tài liệu hóa dòng thời gian, nguyên nhân gốc, tác động, các hành động khắc phục và bài học kinh nghiệm. Mục tiêu là cải tiến hệ thống liên tục, không phải đổ lỗi cho cá nhân. Postmortem là điều cần thiết để xây dựng văn hóa độ tin cậy.

### #580. Sự khác biệt giữa số liệu và log trong observability là gì?
**Mức độ:** `Senior`

Số liệu là các giá trị số được tổng hợp theo thời gian (bộ đếm, thước đo, biểu đồ tần suất) được tối ưu hóa cho alerting và dashboard. Log là các sự kiện văn bản chi tiết được tối ưu hóa cho debugging. Trace thêm sự tương quan giữa các dịch vụ. Số liệu được sử dụng để phát hiện vấn đề, sau đó log để hiểu chi tiết.

### #581. Làm thế nào để cấu hình cảnh báo hiệu quả cho một Airflow DAG quan trọng?
**Mức độ:** `Senior`

Một cảnh báo hiệu quả kết hợp nhiều tín hiệu: lỗi tác vụ (on_failure_callback), SLA miss nếu DAG vượt quá thời gian dự kiến và thiếu thực thi (giám sát bên ngoài nếu scheduler bị down). Điều quan trọng là tránh alert fatigue bằng cách cấu hình ngưỡng phù hợp và bao gồm ngữ cảnh cần thiết (DAG, task, run_id, log) để chẩn đoán nhanh.

### #582. Trong Great Expectations, Checkpoint là gì?
**Mức độ:** `Senior`

Checkpoint là một cấu hình điều phối việc xác thực một hoặc nhiều Batch dữ liệu so với Expectation Suite của chúng. Nó định nghĩa dữ liệu nào cần xác thực, với Expectation nào và hành động nào cần thực thi sau đó (thông báo, tài liệu). Checkpoint có thể được gọi từ Airflow hoặc dbt để tích hợp xác thực vào pipeline.

### #583. Chiến lược nào nên được áp dụng để tránh alert fatigue trong hệ thống giám sát?
**Mức độ:** `Senior`

Alert fatigue xảy ra khi các nhóm bị quá tải với các cảnh báo không thể thực thi và cuối cùng phớt lờ chúng. Để tránh điều này, mỗi cảnh báo phải có thể thực thi được với một runbook liên kết, các ngưỡng phải được hiệu chỉnh để tránh các kết quả dương tính giả, và các cảnh báo phải được định tuyến đến đúng nhóm. Việc xem xét cảnh báo thường xuyên cho phép điều chỉnh và loại bỏ những cảnh báo không còn liên quan.

### #584. Soda phát hiện các bất thường về khối lượng dữ liệu như thế nào?
**Mức độ:** `Senior`

Soda sử dụng các kiểm tra như row_count với các điều kiện (between, change) và có thể áp dụng phát hiện bất thường thống kê học mẫu khối lượng lịch sử. Ví dụ, phát hiện bất thường cho row_count cảnh báo nếu khối lượng lệch đáng kể so với xu hướng lịch sử. Điều này cho phép phát hiện các sự cố ingestion (dữ liệu thiếu) hoặc trùng lặp mà không xác định ngưỡng cố định.

### #585. MTTR là gì và tại sao nó là một số liệu quan trọng đối với các nhóm dữ liệu?
**Mức độ:** `Senior`

MTTR (Mean Time To Resolution/Recovery) đo lường thời gian trung bình giữa phát hiện sự cố và giải quyết. Đây là chỉ số chính của sự trưởng thành vận hành vì nó phản ánh khả năng của nhóm để chẩn đoán và sửa chữa các vấn đề nhanh chóng. MTTR thấp yêu cầu runbook tốt, giám sát hiệu quả và kiến thức hệ thống tốt. MTTD (Mean Time To Detection) cũng có thể được theo dõi.

### #586. Làm thế nào để tích hợp Great Expectations vào một pipeline dbt?
**Mức độ:** `Senior`

Việc tích hợp có thể được thực hiện thông qua dbt-expectations (gói dbt với các macro lấy cảm hứng từ GE) hoặc bằng cách gọi GE Checkpoint sau khi chạy dbt. dbt-expectations cho phép viết các bài kiểm tra tương tự như Expectation trực tiếp trong các file schema.yml. Đối với GE gốc, việc điều phối với Airflow có thể thực thi một Checkpoint sau dbt run. Cách tiếp cận phụ thuộc vào độ phức tạp của các xác thực cần thiết.

### #587. Phương pháp tốt nhất để cấu trúc log trong một pipeline PySpark là gì?
**Mức độ:** `Senior`

Sử dụng structured logging (JSON) với các trường ngữ cảnh như job_id, stage, partition cho phép lọc và tương quan log trong môi trường phân tán. Tránh print() vì log bị mất trong các worker. Cấu hình log4j cho Spark và sử dụng Python logging với các trình xử lý tùy chỉnh. Log nên được tập trung hóa (Cloud Logging, ELK) để có chế độ xem thống nhất.

### #588. Làm thế nào để phát hiện schema drift trong một pipeline ingestion?
**Mức độ:** `Senior`

Schema drift xảy ra khi nguồn sửa đổi cấu trúc của nó (cột mới, loại thay đổi). Để phát hiện nó: xác thực schema khi ingestion (so sánh với schema dự kiến), sử dụng các công cụ như Soda hoặc GE với kiểm tra schema, hoặc bật cảnh báo schema evolution trong Fivetran/Airbyte. Một schema registry (Avro, Protobuf) có thể thực thi tính tương thích upstream.

### #589. Trong một sự cố production, mục tiêu chính của giai đoạn giảm thiểu là gì?
**Mức độ:** `Senior`

Mitigation nhằm khôi phục dịch vụ nhanh nhất có thể, ngay cả khi đó không phải là giải pháp dứt khoát. Ví dụ, rollback, vô hiệu hóa tính năng, mở rộng tài nguyên, hoặc định tuyến lại lưu lượng. Điều tra nguyên nhân gốc đến sau khi ổn định. Cách tiếp cận này ưu tiên giảm tác động lên người dùng trên hết, tuân theo nguyên tắc giới hạn blast radius.

### #590. Phương pháp nào nên áp dụng để giám sát chất lượng dữ liệu trong môi trường streaming?
**Mức độ:** `Senior`

Trong streaming, các xác thực phải nhẹ để không ảnh hưởng đến độ trễ. Sử dụng các kiểm tra inline trên các số liệu được tổng hợp (counts, phân phối) hơn là các xác thực theo hàng. Triển khai cửa sổ thời gian để tổng hợp các bất thường và tránh cảnh báo theo từng tin nhắn. Dead letter queue thu thập các tin nhắn không hợp lệ để phân tích sau mà không chặn luồng chính.
