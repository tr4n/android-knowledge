# 17. Spring Boot Actuator

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#357** (`Mid-level`) — Dependency Maven nào kích hoạt Spring Boot Actuator?
- **#358** (`Mid-level`) — Đường dẫn mặc định cho các endpoint Actuator là gì?
- **#359** (`Mid-level`) — Spring Boot Actuator expose những endpoint nào qua HTTP theo mặc định?
- **#360** (`Mid-level`) — Status nào cho biết ứng dụng đã sẵn sàng nhận traffic?
- **#361** (`Mid-level`) — Spring Boot Actuator sử dụng thư viện nào để thu thập metric?
- **#362** (`Mid-level`) — Làm thế nào để hiển thị đầy đủ chi tiết của endpoint /health?
- **#363** (`Mid-level`) — Làm thế nào để expose tất cả các endpoint Actuator qua HTTP?
- **#364** (`Mid-level`) — Cần triển khai interface nào để tạo một health indicator tùy chỉnh?
- **#365** (`Mid-level`) — Endpoint nào cung cấp các metric của ứng dụng dưới dạng dữ liệu số?
- **#366** (`Mid-level`) — Làm thế nào để tạo một counter tùy chỉnh với Micrometer?
- **#367** (`Mid-level`) — Sự khác biệt giữa Counter và Gauge là gì?
- **#368** (`Mid-level`) — Làm thế nào để tích hợp Prometheus với Spring Boot Actuator?
- **#369** (`Mid-level`) — Endpoint nào cho phép xem tất cả các biến môi trường?
- **#370** (`Mid-level`) — Làm thế nào để bảo mật các endpoint Actuator bằng Spring Security?
- **#371** (`Mid-level`) — Làm thế nào để loại trừ một endpoint cụ thể khỏi việc hiển thị qua HTTP?
- **#372** (`Mid-level`) — Làm thế nào để hiển thị các endpoint Actuator trên một cổng khác với cổng ứng dụng?
- **#373** (`Mid-level`) — Loại metric nào của Micrometer cho phép đo thời gian thực thi của một thao tác?
- **#374** (`Mid-level`) — Với cấu hình mặc định trong Spring Boot hiện tại, điều gì xảy ra với các request HTTP đang xử lý khi ứng dụng nhận SIGTERM?
- **#375** (`Mid-level`) — Endpoint nào cho phép kích hoạt graceful shutdown của ứng dụng từ xa?
- **#376** (`Mid-level`) — Nên áp dụng chiến lược nào để cấu hình các endpoint Actuator trong môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #357. Dependency Maven nào kích hoạt Spring Boot Actuator?
**Mức độ:** `Mid-level`

Việc thêm spring-boot-starter-actuator vào build sẽ đưa module Actuator vào dự án, sau đó auto-configuration của Spring Boot đăng ký các endpoint có sẵn mà không cần viết thêm code. Endpoint nào truy cập được qua HTTP là một lựa chọn riêng, được điều khiển bởi management.endpoints.web.exposure.include.

### #358. Đường dẫn mặc định cho các endpoint Actuator là gì?
**Mức độ:** `Mid-level`

Theo mặc định, tất cả các endpoint Actuator được hiển thị dưới tiền tố /actuator. Quy ước này nhóm tất cả các endpoint giám sát vào một vị trí duy nhất và đơn giản hóa bảo mật bằng cách nhắm vào tiền tố cụ thể này. Tiền tố có thể được tùy chỉnh thông qua thuộc tính management.endpoints.web.base-path nếu cần.

### #359. Spring Boot Actuator expose những endpoint nào qua HTTP theo mặc định?
**Mức độ:** `Mid-level`

Theo mặc định, management.endpoints.web.exposure.include chỉ chứa health, nên /actuator/info không truy cập được qua HTTP. Info và mọi endpoint khác phải được thêm rõ ràng vào danh sách include, nhờ đó bề mặt tấn công mặc định được giữ nhỏ nhất có thể.

### #360. Status nào cho biết ứng dụng đã sẵn sàng nhận traffic?
**Mức độ:** `Mid-level`

Status UP nghĩa là ứng dụng đang hoạt động chính xác và có thể xử lý các request. Status này được trả về bởi endpoint /health khi tất cả các health indicator báo cáo trạng thái khỏe mạnh. Spring Boot sử dụng status này để thông báo cho các load balancer và orchestrator như Kubernetes rằng instance đang hoạt động và có thể nhận traffic của người dùng.

### #361. Spring Boot Actuator sử dụng thư viện nào để thu thập metric?
**Mức độ:** `Mid-level`

Micrometer là thư viện metric được tích hợp vào Spring Boot Actuator kể từ phiên bản 2.0. Nó cung cấp một API vendor-neutral cho phép export metric tới các hệ thống monitoring khác nhau như Prometheus, Datadog hoặc Graphite. Micrometer trừu tượng hóa sự khác biệt giữa các hệ thống này và cho phép chuyển đổi backend monitoring mà không cần thay đổi mã ứng dụng.

### #362. Làm thế nào để hiển thị đầy đủ chi tiết của endpoint /health?
**Mức độ:** `Mid-level`

Thuộc tính management.endpoint.health.show-details kiểm soát khả năng hiển thị chi tiết tình trạng. Giá trị always hiển thị chi tiết của tất cả health indicator cho mọi người dùng, bao gồm cả trạng thái của các thành phần như cơ sở dữ liệu hoặc bộ nhớ đệm. Trong môi trường production, nên dùng when-authorized để giới hạn quyền truy cập chi tiết chỉ cho người dùng đã xác thực, qua đó tránh để lộ thông tin nhạy cảm về hạ tầng.

### #363. Làm thế nào để expose tất cả các endpoint Actuator qua HTTP?
**Mức độ:** `Mid-level`

Thuộc tính management.endpoints.web.exposure.include liệt kê các endpoint được expose qua HTTP, và ký tự đại diện * sẽ expose mọi endpoint có thể truy cập. Cách này tiện lợi khi phát triển nhưng rủi ro trong production vì nó công khai các endpoint như /beans hoặc /env. Expose và quyền truy cập (access) là hai chuyện riêng: heapdump và shutdown vẫn không thể truy cập trừ khi mức access của chúng được nâng lên.

### #364. Cần triển khai interface nào để tạo một health indicator tùy chỉnh?
**Mức độ:** `Mid-level`

Interface HealthIndicator cho phép tạo một thành phần kiểm tra tình trạng tùy chỉnh sẽ được Spring Boot tự động phát hiện. Phương thức health trả về một đối tượng Health chứa trạng thái và các chi tiết tùy chọn. Cách tiếp cận này được dùng để giám sát các tài nguyên cụ thể như một API bên ngoài, một hệ thống tập tin, hoặc một kết nối tới dịch vụ bên thứ ba. Spring Boot tự động tổng hợp tất cả các health indicator để tính toán trạng thái tổng thể.

### #365. Endpoint nào cung cấp các metric của ứng dụng dưới dạng dữ liệu số?
**Mức độ:** `Mid-level`

Endpoint /metrics cung cấp tất cả các metric được Micrometer thu thập, bao gồm metric JVM, thống kê HTTP, connection pool và các metric tùy chỉnh. Trước tiên nó liệt kê các tên metric có sẵn, sau đó cho phép truy cập các giá trị chi tiết qua /metrics/metric.name. Dữ liệu này rất cần thiết để hiểu hiệu suất và hành vi của ứng dụng trong môi trường production.

### #366. Làm thế nào để tạo một counter tùy chỉnh với Micrometer?
**Mức độ:** `Mid-level`

Phương thức Counter.builder tạo ra một counter tăng đơn điệu. Nó cho phép đặt tên cho metric và thêm tag để phân đoạn dữ liệu. Việc đăng ký với MeterRegistry giúp counter khả dụng trong endpoint /metrics. Counter phù hợp để đo lường các sự kiện như số lượng request đã xử lý, lỗi đã xảy ra hoặc tin nhắn đã gửi.

### #367. Sự khác biệt giữa Counter và Gauge là gì?
**Mức độ:** `Mid-level`

Counter là một metric chỉ có thể tăng và đo các tổng tích lũy như số lượng request. Gauge có thể tăng hoặc giảm và biểu thị một giá trị tức thời như mức sử dụng bộ nhớ hiện tại hoặc số lượng kết nối đang hoạt động. Counter được đặt lại về 0 khi ứng dụng khởi động lại, trong khi Gauge luôn phản ánh trạng thái hiện tại của hệ thống mà không có lịch sử.

### #368. Làm thế nào để tích hợp Prometheus với Spring Boot Actuator?
**Mức độ:** `Mid-level`

Việc thêm micrometer-registry-prometheus sẽ tự động cấu hình một registry Prometheus và endpoint prometheus, endpoint này cung cấp các chỉ số (metrics) ở định dạng văn bản Prometheus. Giống như mọi endpoint khác ngoài health, nó phải được thêm vào management.endpoints.web.exposure.include thì Prometheus mới có thể scrape /actuator/prometheus.

### #369. Endpoint nào cho phép xem tất cả các biến môi trường?
**Mức độ:** `Mid-level`

Endpoint /env hiển thị các nguồn thuộc tính (property source) của Environment: biến môi trường, thuộc tính hệ thống và các tệp cấu hình. Các giá trị bị che theo mặc định và chỉ được hiển thị qua management.endpoint.env.show-values, thuộc tính này nên giữ ở never hoặc when-authorized trong môi trường production, vì các giá trị có thể chứa mật khẩu hoặc khóa API.

### #370. Làm thế nào để bảo mật các endpoint Actuator bằng Spring Security?
**Mức độ:** `Mid-level`

Trong một bean SecurityFilterChain, authorizeHttpRequests với requestMatchers trên /actuator/** và hasRole(ADMIN) sẽ giới hạn các endpoint chỉ cho quản trị viên. Khi định nghĩa chain này, cấu hình bảo mật actuator mặc định của Spring Boot sẽ lùi lại, nên phải tự viết toàn bộ quy tắc, thường là giữ /actuator/health công khai cho các probe.

### #371. Làm thế nào để loại trừ một endpoint cụ thể khỏi việc hiển thị qua HTTP?
**Mức độ:** `Mid-level`

Thuộc tính management.endpoints.web.exposure.exclude loại bỏ các endpoint khỏi việc hiển thị qua HTTP trong khi phần còn lại của danh sách include vẫn được áp dụng, và nó được ưu tiên hơn include. Việc loại trừ không thay đổi quyền truy cập: các endpoint vẫn khả dụng qua JMX nếu được hiển thị ở đó. Cách này phù hợp với các cấu hình hiển thị * nhưng cần ẩn /env hoặc /beans.

### #372. Làm thế nào để hiển thị các endpoint Actuator trên một cổng khác với cổng ứng dụng?
**Mức độ:** `Mid-level`

Thuộc tính management.server.port cấu hình một máy chủ nhúng riêng biệt cho các endpoint Actuator. Sự tách biệt này cải thiện bảo mật bằng cách cho phép chặn cổng management ở cấp firewall hoặc chỉ cho phép truy cập từ mạng nội bộ. Cấu hình này được khuyến nghị trong môi trường production để cô lập các tính năng quản trị khỏi lưu lượng người dùng và tạo điều kiện cho các chiến lược bảo mật mạng.

### #373. Loại metric nào của Micrometer cho phép đo thời gian thực thi của một thao tác?
**Mức độ:** `Mid-level`

Timer ghi nhận cả số lần một thao tác được chạy lẫn thời gian thực thi của nó, nên mọi Timer đều báo cáo ít nhất một số đếm (count) và tổng thời gian. Phân vị và histogram chỉ được bật khi chủ động chọn qua publishPercentiles hoặc publishPercentileHistogram. Timer phù hợp cho các yêu cầu HTTP, các lệnh gọi cơ sở dữ liệu hoặc các bước batch, và Spring Boot đã tự ghi nhận các request HTTP phía server dưới tên http.server.requests.

### #374. Với cấu hình mặc định trong Spring Boot hiện tại, điều gì xảy ra với các request HTTP đang xử lý khi ứng dụng nhận SIGTERM?
**Mức độ:** `Mid-level`

Từ Spring Boot 3.4, server.shutdown mặc định là graceful trên Tomcat, Jetty và Reactor Netty: server ngừng nhận request mới và để các request đang hoạt động hoàn tất, trong giới hạn của spring.lifecycle.timeout-per-shutdown-phase. Đặt server.shutdown=immediate sẽ khôi phục hành vi cũ.

### #375. Endpoint nào cho phép kích hoạt graceful shutdown của ứng dụng từ xa?
**Mức độ:** `Mid-level`

Endpoint /shutdown đóng application context theo kiểu graceful khi nhận được request HTTP POST. Quyền truy cập của nó mặc định là none, nên cần đặt management.endpoint.shutdown.access=unrestricted và cũng phải liệt kê nó trong management.endpoints.web.exposure.include. Endpoint này luôn phải được đặt sau một cơ chế xác thực mạnh.

### #376. Nên áp dụng chiến lược nào để cấu hình các endpoint Actuator trong môi trường production?
**Mức độ:** `Mid-level`

Trong môi trường production, nên chỉ expose các endpoint cần thiết như /health và /metrics thông qua một whitelist rõ ràng. Các endpoint nhạy cảm như /env, /heapdump hoặc /shutdown phải bị tắt hoặc được bảo vệ bằng xác thực mạnh. Sử dụng một cổng management riêng và ẩn chi tiết /health trừ với người dùng đã xác thực sẽ cải thiện bảo mật. Cách tiếp cận phòng thủ này giảm thiểu bề mặt tấn công trong khi vẫn giữ được các khả năng monitoring thiết yếu.
