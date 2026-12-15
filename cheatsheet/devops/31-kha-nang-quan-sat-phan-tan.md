# 31. Khả năng quan sát phân tán

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#657** (`Senior`) — Span là gì trong bối cảnh distributed tracing?
- **#658** (`Senior`) — Sự khác biệt giữa một trace và một span là gì?
- **#659** (`Senior`) — OpenTelemetry (OTEL) là gì?
- **#660** (`Senior`) — Context propagation trong distributed tracing là gì?
- **#661** (`Senior`) — Ba trụ cột của observability là gì?
- **#662** (`Senior`) — Jaeger là gì?
- **#663** (`Senior`) — Làm thế nào để instrument một ứng dụng với OpenTelemetry?
- **#664** (`Senior`) — Vai trò của tiêu chuẩn W3C Trace Context là gì?
- **#665** (`Senior`) — Sự khác biệt giữa head-based sampling và tail-based sampling là gì?
- **#666** (`Senior`) — Làm thế nào để tương quan logs, metrics và traces trong một kiến trúc observability?
- **#667** (`Senior`) — Jaeger hỗ trợ những backend lưu trữ nào?
- **#668** (`Senior`) — OpenTelemetry Collector là gì?
- **#669** (`Senior`) — Làm thế nào để khắc phục độ trễ cao trong kiến trúc microservices bằng distributed tracing?
- **#670** (`Senior`) — Span attribute là gì và mục đích của nó là gì?
- **#671** (`Senior`) — Sự khác biệt giữa span events và span logs là gì?
- **#672** (`Senior`) — Làm thế nào để quản lý performance overhead của distributed tracing trong production?
- **#673** (`Senior`) — Khái niệm semantic conventions trong OpenTelemetry là gì?
- **#674** (`Senior`) — Adaptive sampling trong Jaeger hoạt động như thế nào?
- **#675** (`Senior`) — Kiến trúc của Jaeger v2 là gì?
- **#676** (`Senior`) — Làm thế nào để dùng trace để chẩn đoán vấn đề phụ thuộc vòng tròn giữa các dịch vụ?
- **#677** (`Senior`) — Sự khác biệt giữa OTLP/gRPC và OTLP/HTTP là gì?
- **#678** (`Senior`) — Làm thế nào để quản lý việc lưu giữ trace trong production nhằm tối ưu chi phí lưu trữ?

---

## Câu hỏi & Câu trả lời nhanh

### #657. Span là gì trong bối cảnh distributed tracing?
**Mức độ:** `Senior`

Một span đại diện cho một đơn vị công việc riêng lẻ trong một trace phân tán, với một tên, timestamp bắt đầu và kết thúc, cùng metadata. Mỗi span ghi lại một thao tác cụ thể như một lệnh gọi HTTP, một truy vấn cơ sở dữ liệu, hoặc việc thực thi một hàm. Các span được tổ chức theo cấp bậc để tạo thành một trace hoàn chỉnh thể hiện luồng của một request qua các dịch vụ.

### #658. Sự khác biệt giữa một trace và một span là gì?
**Mức độ:** `Senior`

Một trace đại diện cho hành trình hoàn chỉnh của một request qua tất cả các dịch vụ trong một kiến trúc phân tán, trong khi một span đại diện cho một thao tác đơn lẻ bên trong trace đó. Một trace bao gồm nhiều span được tổ chức theo cấp bậc với các quan hệ parent-child. Ví dụ, một request HTTP có thể tạo ra một trace chứa các span cho routing, validation, các lệnh gọi cơ sở dữ liệu, và các lệnh gọi đến dịch vụ khác.

### #659. OpenTelemetry (OTEL) là gì?
**Mức độ:** `Senior`

OpenTelemetry là một framework observability mã nguồn mở, trung lập với nhà cung cấp, cung cấp các API, SDK và công cụ để instrument, tạo, thu thập và xuất dữ liệu telemetry (traces, metrics, logs). Nó ra đời từ việc hợp nhất OpenTracing và OpenCensus và đang trở thành tiêu chuẩn CNCF cho observability cloud-native. OpenTelemetry ngăn ngừa vendor lock-in bằng cách chuẩn hóa việc thu thập telemetry.

### #660. Context propagation trong distributed tracing là gì?
**Mức độ:** `Senior`

Context propagation là cơ chế chuyển ngữ cảnh trace (trace ID, span ID, flags) giữa các dịch vụ trong một kiến trúc phân tán. Nó thường sử dụng các HTTP header như traceparent và tracestate được định nghĩa bởi tiêu chuẩn W3C Trace Context. Nếu không có context propagation, mỗi dịch vụ sẽ tạo ra các trace tách biệt thay vì một trace thống nhất thể hiện toàn bộ luồng request.

### #661. Ba trụ cột của observability là gì?
**Mức độ:** `Senior`

Ba trụ cột của observability là metrics, logs và traces (distributed tracing). Metrics cung cấp các tổng hợp định lượng như độ trễ trung bình hoặc mức sử dụng CPU. Logs ghi lại các sự kiện rời rạc kèm ngữ cảnh. Traces thể hiện hành trình của các request qua các dịch vụ. Việc tương quan ba trụ cột này cho phép khắc phục sự cố hệ thống phân tán một cách hiệu quả.

### #662. Jaeger là gì?
**Mức độ:** `Senior`

Jaeger là một nền tảng distributed tracing mã nguồn mở do Uber phát triển và hiện là dự án graduated của CNCF. Nó cho phép giám sát và khắc phục sự cố các kiến trúc microservices bằng cách thu thập, lưu trữ và trực quan hóa các trace. Jaeger hỗ trợ nhiều backend lưu trữ như Cassandra, Elasticsearch và Badger, đồng thời triển khai giao thức OpenTelemetry OTLP để nhận các trace.

### #663. Làm thế nào để instrument một ứng dụng với OpenTelemetry?
**Mức độ:** `Senior`

Việc instrument OpenTelemetry có thể là tự động hoặc thủ công. Instrument tự động sử dụng các agent hoặc thư viện auto-instrumentation tự động phát hiện và instrument các framework phổ biến như HTTP client, cơ sở dữ liệu và message queue. Instrument thủ công sử dụng các API OpenTelemetry để tạo span tùy chỉnh và thêm các thuộc tính đặc thù theo nghiệp vụ. Cả hai cách tiếp cận có thể được kết hợp để đạt độ phủ hoàn chỉnh.

### #664. Vai trò của tiêu chuẩn W3C Trace Context là gì?
**Mức độ:** `Senior`

W3C Trace Context là một tiêu chuẩn định nghĩa cách lan truyền ngữ cảnh trace giữa các dịch vụ qua các HTTP header (traceparent và tracestate). Nó chuẩn hóa định dạng của trace ID, span ID và trace flags, cho phép khả năng tương tác giữa các công cụ tracing khác nhau. Header traceparent chứa version, trace-id, parent-id và trace-flags theo định dạng 00-{trace-id}-{parent-id}-{trace-flags}, đảm bảo tương thích cross-vendor.

### #665. Sự khác biệt giữa head-based sampling và tail-based sampling là gì?
**Mức độ:** `Senior`

Head-based sampling đưa ra quyết định có trace hay không ngay từ đầu request, dựa trên các quy tắc đơn giản như tỷ lệ phần trăm cố định (ví dụ: 1% tất cả request). Tail-based sampling chờ trace hoàn chỉnh kết thúc rồi mới quyết định, cho phép sampling dựa trên độ trễ, lỗi hoặc các đặc tính khác. Tail-based sampling nắm bắt các trường hợp có vấn đề tốt hơn nhưng tốn nhiều tài nguyên hơn vì tất cả trace phải được thu thập tạm thời.

### #666. Làm thế nào để tương quan logs, metrics và traces trong một kiến trúc observability?
**Mức độ:** `Senior`

Việc tương quan sử dụng các định danh chung như trace_id và span_id được tiêm vào log. Log có cấu trúc bao gồm các ID này, cho phép điều hướng từ một trace đến các log liên quan. Metric có thể được làm giàu bằng các label chứa thuộc tính span (service.name, http.method). Các nền tảng observability hiện đại như Grafana hợp nhất dữ liệu này, cho phép nhấp vào một span để xem log, hoặc tạo metric phái sinh từ trace (exemplars).

### #667. Jaeger hỗ trợ những backend lưu trữ nào?
**Mức độ:** `Senior`

Jaeger hỗ trợ nhiều backend lưu trữ phù hợp với các trường hợp sử dụng khác nhau. In-memory storage cho phát triển và kiểm thử. Badger cho triển khai embedded cục bộ. Cassandra cho production khối lượng lớn với khả năng mở rộng theo chiều ngang. Elasticsearch và OpenSearch cho full-text search và phân tích nâng cao. ClickHouse thử nghiệm cho các workload phân tích. Lựa chọn phụ thuộc vào khối lượng trace, yêu cầu tìm kiếm và nhu cầu lưu giữ.

### #668. OpenTelemetry Collector là gì?
**Mức độ:** `Senior`

OpenTelemetry Collector là một thành phần trung lập với nhà cung cấp, nhận, xử lý và xuất dữ liệu telemetry. Nó hoạt động như một proxy giữa các ứng dụng được instrument và các backend observability. Collector hỗ trợ nhiều giao thức thu nạp (OTLP, Jaeger, Zipkin), cho phép lọc, biến đổi, làm giàu dữ liệu và xuất đến nhiều đích đồng thời. Nó giảm tải cho ứng dụng và tập trung hóa cấu hình xuất.

### #669. Làm thế nào để khắc phục độ trễ cao trong kiến trúc microservices bằng distributed tracing?
**Mức độ:** `Senior`

Để khắc phục độ trễ với distributed tracing, tìm các trace có độ trễ cao qua Jaeger UI bằng cách lọc duration > ngưỡng. Kiểm tra waterfall view để xác định các span có thời lượng quá mức. Kiểm tra các span tuần tự có thể được song song hóa. Phân tích thuộc tính của các span chậm (truy vấn DB, lệnh gọi bên ngoài). So sánh với các trace bình thường để cô lập bottleneck. Annotation của span có thể tiết lộ các lần GC pause, retry hoặc timeout.

### #670. Span attribute là gì và mục đích của nó là gì?
**Mức độ:** `Senior`

Span attribute là một cặp key-value gắn vào một span để làm giàu ngữ cảnh bằng metadata như http.method, http.status_code, db.statement hoặc dữ liệu nghiệp vụ tùy chỉnh. Attribute cho phép lọc, nhóm và phân tích trace. OpenTelemetry định nghĩa semantic conventions chuẩn hóa các tên attribute phổ biến để đảm bảo tính nhất quán giữa các dịch vụ và công cụ. Tránh thêm các attribute có cardinality cao như user ID để hạn chế bùng nổ tổ hợp.

### #671. Sự khác biệt giữa span events và span logs là gì?
**Mức độ:** `Senior`

Trong OpenTelemetry, span events đã thay thế span logs từ API OpenTracing cũ. Span events đại diện cho các thời điểm trong quá trình thực thi span, với một tên và các thuộc tính tùy chọn. Chúng ghi lại các sự kiện rời rạc như một exception được ném ra, cache miss hoặc retry. Khác với log ứng dụng thông thường, span events luôn được gắn vào một span cha và là một phần của trace.

### #672. Làm thế nào để quản lý performance overhead của distributed tracing trong production?
**Mức độ:** `Senior`

Để giảm thiểu overhead của tracing trong production, dùng sampling để chỉ trace một tỷ lệ phần trăm request (ví dụ: 1-5%). Ưu tiên head-based sampling để giảm tải hoặc tail-based sampling để nắm bắt các trường hợp có vấn đề. Dùng OpenTelemetry Collector ở chế độ agent để chuyển việc xử lý ra khỏi ứng dụng. Giới hạn số attribute mỗi span và tránh các attribute có cardinality cao. Cấu hình batch export để giảm các lệnh gọi mạng. Overhead được cấu hình tốt duy trì dưới 1-3% độ trễ.

### #673. Khái niệm semantic conventions trong OpenTelemetry là gì?
**Mức độ:** `Senior`

Semantic conventions của OpenTelemetry là các tiêu chuẩn định nghĩa tên và giá trị attribute, tên span và tên metric để đảm bảo tính nhất quán giữa các dịch vụ và ngôn ngữ. Ví dụ, http.method cho phương thức HTTP, db.system cho loại cơ sở dữ liệu (postgresql, mongodb), service.name để định danh dịch vụ. Các quy ước này cho phép các công cụ observability hiểu dữ liệu một cách thống nhất, tạo điều kiện tạo các dashboard và alert có thể tái sử dụng.

### #674. Adaptive sampling trong Jaeger hoạt động như thế nào?
**Mức độ:** `Senior`

Adaptive sampling trong Jaeger tự động điều chỉnh tỷ lệ sampling cho từng dịch vụ dựa trên lưu lượng quan sát được để duy trì khối lượng trace mục tiêu. Các collector tổng hợp thống kê throughput theo dịch vụ và endpoint. Post-aggregator định kỳ tính toán xác suất sampling tối ưu cho mỗi dịch vụ, được lưu trong backend (Cassandra, Elasticsearch, Badger). Các SDK lấy các xác suất này qua endpoint /sampling. Điều này tránh làm quá tải các dịch vụ lưu lượng thấp trong khi vẫn sampling đầy đủ các dịch vụ khối lượng lớn.

### #675. Kiến trúc của Jaeger v2 là gì?
**Mức độ:** `Senior`

Jaeger v2 đơn giản hóa kiến trúc bằng cách hợp nhất collector, query và storage vào một binary duy nhất dựa trên OpenTelemetry Collector. Nó dùng cấu hình OpenTelemetry gốc (receivers, processors, exporters) thay vì cấu hình tùy chỉnh của Jaeger v1. Các thành phần giao tiếp qua OTLP (OpenTelemetry Protocol). Jaeger v2 hỗ trợ cùng các backend lưu trữ như v1 (Cassandra, Elasticsearch, Badger) nhưng qua các extension OTEL. Kiến trúc thống nhất này đơn giản hóa việc triển khai Kubernetes và giảm độ phức tạp vận hành.

### #676. Làm thế nào để dùng trace để chẩn đoán vấn đề phụ thuộc vòng tròn giữa các dịch vụ?
**Mức độ:** `Senior`

Phụ thuộc vòng tròn xuất hiện trong trace dưới dạng các span đệ quy, trong đó dịch vụ A gọi dịch vụ B mà dịch vụ B lại gọi ngược dịch vụ A, tạo ra vòng lặp vô hạn hoặc timeout. Trong Jaeger UI, tìm các trace có độ sâu bất thường hoặc thời lượng quá mức. Kiểm tra service dependency graph để trực quan hóa mối quan hệ giữa các dịch vụ. Các span thể hiện thứ tự thời gian của các lệnh gọi, làm lộ ra các chu trình. Sự hiện diện của các retry span hoặc lỗi timeout thường là một triệu chứng. Giải pháp: tái cấu trúc kiến trúc để phá vỡ các chu trình hoặc giới thiệu một event bus bất đồng bộ.

### #677. Sự khác biệt giữa OTLP/gRPC và OTLP/HTTP là gì?
**Mức độ:** `Senior`

OTLP (OpenTelemetry Protocol) hỗ trợ hai phương thức truyền tải: gRPC và HTTP. OTLP/gRPC dùng HTTP/2 với streaming hai chiều, hiệu quả hơn cho khối lượng lớn nhờ nén tích hợp và multiplexing. OTLP/HTTP dùng HTTP/1.1 hoặc HTTP/2 với JSON hoặc Protobuf, đơn giản hơn để debug và đi qua các proxy/firewall hạn chế tốt hơn. gRPC mang lại hiệu năng tốt hơn và độ trễ thấp hơn. HTTP mang lại khả năng tương thích và debug tốt hơn. Lựa chọn phụ thuộc vào hạ tầng mạng và các ràng buộc bảo mật.

### #678. Làm thế nào để quản lý việc lưu giữ trace trong production nhằm tối ưu chi phí lưu trữ?
**Mức độ:** `Senior`

Để tối ưu việc lưu giữ trace, định nghĩa các chính sách phân biệt theo mức độ nghiêm trọng. Trace bình thường: lưu giữ ngắn (7-30 ngày). Trace có lỗi: lưu giữ dài (90 ngày). Dùng TTL (Time To Live) trong backend lưu trữ. Với Elasticsearch, dùng ILM (Index Lifecycle Management) để lưu trữ vào tầng cold storage rồi xóa. Với Cassandra, cấu hình TTL theo từng bảng. Triển khai tail-based sampling để chỉ lưu các trace đáng quan tâm. Xuất các trace quan trọng sang S3/GCS để lưu trữ dài hạn với chi phí thấp hơn.
