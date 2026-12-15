# 19. Logging, Monitoring & Observability

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#371** (`Mid-level`) — Interface ILogger trong .NET là gì?
- **#372** (`Mid-level`) — Các mức log có sẵn trong ILogger, từ nhẹ nhất đến nghiêm trọng nhất, là gì?
- **#373** (`Mid-level`) — Sự khác biệt chính giữa LogLevel.Debug và LogLevel.Trace là gì?
- **#374** (`Mid-level`) — Làm thế nào để inject ILogger vào một class service trong .NET?
- **#375** (`Mid-level`) — Structured logging là gì và nó mang lại lợi ích gì?
- **#376** (`Mid-level`) — Sử dụng cú pháp nào cho structured logging với ILogger?
- **#377** (`Mid-level`) — Tại sao nên tránh nội suy chuỗi với ILogger?
- **#378** (`Mid-level`) — Serilog là gì và nó liên quan đến ILogger như thế nào?
- **#379** (`Mid-level`) — Sink trong ngữ cảnh của Serilog là gì?
- **#380** (`Mid-level`) — Làm thế nào để cấu hình mức log tối thiểu trong Serilog?
- **#381** (`Mid-level`) — Azure Application Insights là gì?
- **#382** (`Mid-level`) — Làm thế nào để cấu hình Application Insights trong một ứng dụng ASP.NET Core?
- **#383** (`Mid-level`) — Health checks được dùng để làm gì trong một ứng dụng .NET?
- **#384** (`Mid-level`) — Làm thế nào để triển khai một health check tùy chỉnh để xác minh kết nối cơ sở dữ liệu?
- **#385** (`Mid-level`) — Sự khác biệt giữa liveness probe và readiness probe là gì?
- **#386** (`Mid-level`) — OpenTelemetry là gì và nó giải quyết vấn đề gì?
- **#387** (`Mid-level`) — Ba trụ cột của observability trong OpenTelemetry là gì?
- **#388** (`Mid-level`) — Làm thế nào để cấu hình distributed tracing với OpenTelemetry trong .NET?
- **#389** (`Mid-level`) — Span trong ngữ cảnh của distributed tracing là gì?
- **#390** (`Mid-level`) — Làm thế nào để tạo các metric tùy chỉnh với OpenTelemetry trong .NET?
- **#391** (`Mid-level`) — Tại sao nên sử dụng trace sampling trong production?
- **#392** (`Mid-level`) — Làm thế nào để tương quan log, trace và metric trong một hệ thống phân tán?

---

## Câu hỏi & Câu trả lời nhanh

### #371. Interface ILogger trong .NET là gì?
**Mức độ:** `Mid-level`

ILogger là interface logging tiêu chuẩn do Microsoft.Extensions.Logging cung cấp. Nó định nghĩa một hợp đồng thống nhất để ghi thông điệp ở các mức độ nghiêm trọng khác nhau, cho phép trừu tượng hóa việc triển khai cụ thể của hệ thống logging. Sự trừu tượng này giúp dễ dàng chuyển đổi provider log mà không cần sửa code ứng dụng và tạo điều kiện cho unit testing thông qua dependency injection.

### #372. Các mức log có sẵn trong ILogger, từ nhẹ nhất đến nghiêm trọng nhất, là gì?
**Mức độ:** `Mid-level`

ILogger định nghĩa sáu mức độ nghiêm trọng được sắp xếp theo thứ tự: Trace cho gỡ lỗi chi tiết, Debug cho thông tin phát triển, Information cho luồng hoạt động bình thường của ứng dụng, Warning cho các tình huống bất thường nhưng không chặn, Error cho các lỗi có thể khôi phục, và Critical cho các lỗi hệ thống cần can thiệp ngay lập tức. Hệ thống phân cấp này cho phép lọc log theo môi trường.

### #373. Sự khác biệt chính giữa LogLevel.Debug và LogLevel.Trace là gì?
**Mức độ:** `Mid-level`

Trace là mức chi tiết nhất, dành cho thông tin chẩn đoán rất chi tiết như luồng thực thi từng dòng, trong khi Debug chứa thông tin hữu ích cho việc phát triển nhưng ít chi tiết hơn. Trong môi trường production, cả hai thường bị vô hiệu hóa, nhưng Trace tạo ra khối lượng lớn hơn nhiều và có thể ảnh hưởng đến hiệu năng ngay cả trong môi trường phát triển nếu dùng sai.

### #374. Làm thế nào để inject ILogger vào một class service trong .NET?
**Mức độ:** `Mid-level`

ILogger được inject thông qua constructor bằng kiểu generic ILogger<T> trong đó T là class mục tiêu. Container dependency injection của .NET tự động phân giải dependency này và cấu hình logger với category tương ứng với tên đầy đủ của class. Cách tiếp cận này cho phép lọc log theo category và tạo điều kiện cho unit testing.

### #375. Structured logging là gì và nó mang lại lợi ích gì?
**Mức độ:** `Mid-level`

Structured logging liên quan đến việc ghi dữ liệu dưới dạng các cặp khóa-giá trị thay vì các chuỗi đơn giản được nối lại. Cách tiếp cận này cho phép các hệ thống tổng hợp log lập chỉ mục và tìm kiếm các thuộc tính riêng lẻ một cách hiệu quả. Ví dụ, tìm tất cả log của một người dùng cụ thể trở thành một truy vấn đơn giản trên trường UserId thay vì tìm kiếm văn bản.

### #376. Sử dụng cú pháp nào cho structured logging với ILogger?
**Mức độ:** `Mid-level`

ILogger sử dụng các placeholder có tên trong dấu ngoặc nhọn bên trong template thông điệp, theo sau là các giá trị tương ứng làm tham số. Tên placeholder trở thành tên thuộc tính có cấu trúc. Điều quan trọng là không dùng nội suy chuỗi vì nó ngăn việc thu thập các thuộc tính có cấu trúc và làm giảm hiệu năng do tạo chuỗi ở mỗi lần gọi.

### #377. Tại sao nên tránh nội suy chuỗi với ILogger?
**Mức độ:** `Mid-level`

Nội suy chuỗi tạo ra chuỗi cuối cùng trước khi gọi logger, ngay cả khi mức log bị vô hiệu hóa. Điều này lãng phí tài nguyên CPU và bộ nhớ một cách không cần thiết. Ngoài ra, các thuộc tính bị mất vì logger nhận được một chuỗi đã được định dạng sẵn, ngăn việc lập chỉ mục có cấu trúc. Sử dụng template với placeholder cho phép logger trì hoãn việc định dạng và thu thập các thuộc tính.

### #378. Serilog là gì và nó liên quan đến ILogger như thế nào?
**Mức độ:** `Mid-level`

Serilog là một thư viện logging của bên thứ ba triển khai mẫu structured logging một cách nguyên bản và có thể mở rộng. Nó có thể được dùng làm provider cho ILogger thông qua gói Serilog.Extensions.Logging, cho phép nhà phát triển tận dụng các tính năng nâng cao trong khi vẫn giữ được sự trừu tượng của ILogger. Serilog cung cấp nhiều sink để ghi đến các đích khác nhau như tệp, cơ sở dữ liệu hoặc dịch vụ cloud.

### #379. Sink trong ngữ cảnh của Serilog là gì?
**Mức độ:** `Mid-level`

Sink là một đích đầu ra cho các sự kiện log trong Serilog. Mỗi sink đại diện cho một cách ghi log đến một hệ thống cụ thể: tệp, console, cơ sở dữ liệu, Elasticsearch, Azure Application Insights, v.v. Serilog cho phép cấu hình nhiều sink cùng lúc, gửi cùng một log đến các đích khác nhau dựa trên nhu cầu giám sát và lưu trữ.

### #380. Làm thế nào để cấu hình mức log tối thiểu trong Serilog?
**Mức độ:** `Mid-level`

Mức tối thiểu được cấu hình thông qua phương thức MinimumLevel khi xây dựng LoggerConfiguration. Có thể định nghĩa một mức mặc định toàn cục và các override theo namespace hoặc source để kiểm soát chi tiết. Cấu hình này cũng có thể được đưa ra ngoài trong appsettings.json thông qua gói Serilog.Settings.Configuration để cho phép thay đổi mà không cần biên dịch lại.

### #381. Azure Application Insights là gì?
**Mức độ:** `Mid-level`

Application Insights là một dịch vụ giám sát hiệu năng ứng dụng (APM) của Azure tự động thu thập các chỉ số hiệu năng, trace yêu cầu, exception và log. Nó cung cấp các tính năng nâng cao như phát hiện bất thường, bản đồ ứng dụng hiển thị các dependency, và truy vấn Kusto để phân tích dữ liệu. Việc tích hợp với .NET được thực hiện thông qua SDK Microsoft.ApplicationInsights.

### #382. Làm thế nào để cấu hình Application Insights trong một ứng dụng ASP.NET Core?
**Mức độ:** `Mid-level`

Việc cấu hình được thực hiện bằng cách gọi AddApplicationInsightsTelemetry trên service builder, với connection string được cung cấp trong cấu hình. SDK tự động cấu hình việc thu thập các yêu cầu HTTP, dependency, exception và chỉ số hiệu năng. Để kiểm soát tinh vi hơn, các tùy chọn cho phép tùy chỉnh sampling, telemetry processor và initializer.

### #383. Health checks được dùng để làm gì trong một ứng dụng .NET?
**Mức độ:** `Mid-level`

Health checks cho phép xác minh trạng thái sức khỏe của một ứng dụng và các dependency của nó theo cách lập trình. Chúng cung cấp các endpoint mà các orchestrator như Kubernetes hoặc load balancer truy vấn để xác định liệu instance có thể nhận lưu lượng hay không. Có liveness check để xác minh ứng dụng có đang chạy không, và readiness check để xác minh nó có thể xử lý yêu cầu không.

### #384. Làm thế nào để triển khai một health check tùy chỉnh để xác minh kết nối cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Một health check tùy chỉnh được triển khai bằng cách tạo một class implement IHealthCheck với phương thức CheckHealthAsync của nó. Phương thức này trả về HealthCheckResult.Healthy, Degraded hoặc Unhealthy dựa trên trạng thái. Đối với cơ sở dữ liệu, có thể dùng các gói có sẵn như AspNetCore.HealthChecks.SqlServer, hoặc triển khai một xác minh tùy chỉnh thực thi một truy vấn đơn giản.

### #385. Sự khác biệt giữa liveness probe và readiness probe là gì?
**Mức độ:** `Mid-level`

Liveness probe kiểm tra xem ứng dụng có còn sống và hoạt động hay không, lỗi sẽ kích hoạt khởi động lại container. Readiness probe kiểm tra xem ứng dụng đã sẵn sàng nhận lưu lượng hay chưa, lỗi sẽ tạm thời loại bỏ instance khỏi load balancer mà không khởi động lại nó. Sự phân biệt này cho phép quản lý các giai đoạn khởi động chậm hoặc quá tải tạm thời mà không gây ra việc khởi động lại không cần thiết.

### #386. OpenTelemetry là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Mid-level`

OpenTelemetry là một tiêu chuẩn mở và là tập hợp các API, SDK và công cụ để thu thập dữ liệu observability: trace, metric và log. Nó giải quyết vấn đề vendor lock-in bằng cách cung cấp một sự trừu tượng chung cho phép xuất dữ liệu đến các backend khác nhau như Jaeger, Zipkin, Prometheus hoặc các dịch vụ cloud. Điều này chuẩn hóa việc instrumentation trên các ngôn ngữ và framework.

### #387. Ba trụ cột của observability trong OpenTelemetry là gì?
**Mức độ:** `Mid-level`

Ba trụ cột là trace (theo dõi đường đi của yêu cầu qua các dịch vụ), metric (các phép đo số liệu tổng hợp như độ trễ hoặc tỷ lệ lỗi) và log (các sự kiện văn bản có dấu thời gian). Cùng nhau, chúng cho phép hiểu hành vi của hệ thống: trace cho thấy luồng, metric cho thấy xu hướng, và log cho thấy chi tiết. OpenTelemetry hợp nhất việc thu thập và tương quan của chúng.

### #388. Làm thế nào để cấu hình distributed tracing với OpenTelemetry trong .NET?
**Mức độ:** `Mid-level`

Việc cấu hình sử dụng builder OpenTelemetry với AddTracing để bật tracing. Các instrumentation tự động như AspNetCore và HttpClient thu thập span mà không cần code thủ công. Một exporter như OTLP, Jaeger hoặc Zipkin gửi dữ liệu đến backend trực quan hóa. SDK tự động truyền ngữ cảnh trace giữa các dịch vụ thông qua các header HTTP W3C Trace Context.

### #389. Span trong ngữ cảnh của distributed tracing là gì?
**Mức độ:** `Mid-level`

Một span đại diện cho một đơn vị công việc trong một trace, với một tên, dấu thời gian bắt đầu và kết thúc, các thuộc tính và một trạng thái. Các span được tổ chức theo phân cấp: một span cha có thể có nhiều span con đại diện cho các thao tác lồng nhau. Tập hợp các span liên quan tạo thành một trace hoàn chỉnh cho phép trực quan hóa đường đi của một yêu cầu qua các dịch vụ và xác định các điểm nghẽn.

### #390. Làm thế nào để tạo các metric tùy chỉnh với OpenTelemetry trong .NET?
**Mức độ:** `Mid-level`

Các metric tùy chỉnh được tạo thông qua một Meter lấy từ MeterProvider. Có sẵn các instrument khác nhau: Counter cho các giá trị tăng dần, Histogram cho phân phối, UpDownCounter cho các giá trị thay đổi, và ObservableGauge cho các phép đo tại một thời điểm. Mỗi instrument có một tên, một đơn vị tùy chọn và các tag để định chiều. Các metric được xuất định kỳ đến backend đã cấu hình.

### #391. Tại sao nên sử dụng trace sampling trong production?
**Mức độ:** `Mid-level`

Sampling giảm khối lượng dữ liệu thu thập bằng cách chỉ giữ lại một phần trăm các trace, từ đó giảm chi phí lưu trữ, mạng và xử lý. Trong môi trường production có lưu lượng cao, thu thập 100% trace sẽ quá tốn kém. Các chiến lược bao gồm sampling theo xác suất, dựa trên tỷ lệ lỗi, hoặc thích ứng theo tải. Điều quan trọng là giữ đủ trace để xác định vấn đề trong khi kiểm soát chi phí.

### #392. Làm thế nào để tương quan log, trace và metric trong một hệ thống phân tán?
**Mức độ:** `Mid-level`

Việc tương quan được thực hiện thông qua các định danh chung: TraceId và SpanId của OpenTelemetry được tự động đưa vào các log có cấu trúc, cho phép truy xuất tất cả log của một trace cụ thể. Các metric có thể được gắn tag với service name để lọc theo thành phần. Các công cụ như Application Insights hoặc Grafana tận dụng các tương quan này để điều hướng giữa các tín hiệu observability khác nhau trong quá trình chẩn đoán.
