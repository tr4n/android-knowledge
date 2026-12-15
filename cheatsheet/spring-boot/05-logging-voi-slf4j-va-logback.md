# 05. Logging với SLF4J và Logback

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#77** (`Junior`) — SLF4J là gì trong hệ sinh thái Java?
- **#78** (`Junior`) — Triển khai logging mặc định trong Spring Boot là gì?
- **#79** (`Junior`) — Làm thế nào để tạo một instance Logger với SLF4J trong một lớp Spring?
- **#80** (`Junior`) — Các cấp độ log tiêu chuẩn trong SLF4J là gì, từ chi tiết nhất đến nghiêm trọng nhất?
- **#81** (`Junior`) — Thuộc tính Spring Boot nào thiết lập cấp độ log cho một package cụ thể?
- **#82** (`Junior`) — Vai trò của Appender trong Logback là gì?
- **#83** (`Junior`) — File cấu hình Logback nào được khuyến nghị cho Spring Boot để sử dụng các phần mở rộng của Spring?
- **#84** (`Junior`) — Phân cấp logger trong Logback là gì?
- **#85** (`Junior`) — Làm thế nào để cấu hình log khác nhau dựa trên Spring profile (dev so với prod) với Logback?
- **#86** (`Junior`) — Lợi ích của RollingFileAppender so với FileAppender đơn giản là gì?
- **#87** (`Junior`) — Thuộc tính Spring Boot nào khiến ứng dụng ghi log vào một file cụ thể?
- **#88** (`Junior`) — Định dạng pattern điển hình để hiển thị ngày, log level, thread và thông điệp là gì?
- **#89** (`Junior`) — MDC (Mapped Diagnostic Context) trong SLF4J là gì?
- **#90** (`Junior`) — Làm thế nào để triển khai logging bất đồng bộ với Logback nhằm cải thiện hiệu năng?
- **#91** (`Junior`) — Structured logging là gì và tại sao nó quan trọng đối với các ứng dụng hiện đại?
- **#92** (`Junior`) — Tại sao bạn nên ưu tiên logger.debug("User: {}", userId) hơn logger.debug("User: " + userId)?
- **#93** (`Junior`) — Trong trường hợp nào nên dùng logger.isDebugEnabled() trước khi ghi một thông điệp?
- **#94** (`Junior`) — Làm thế nào để một ứng dụng Spring Boot xây dựng bằng các starter sử dụng Log4j2 để ghi log?
- **#95** (`Junior`) — Theo mặc định, khi không có cấu hình logging nào, Spring Boot ghi log ra đâu?
- **#96** (`Junior`) — Phương pháp tốt nhất để ghi log các exception trong Spring Boot là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #77. SLF4J là gì trong hệ sinh thái Java?
**Mức độ:** `Junior`

SLF4J (Simple Logging Facade for Java) là một facade trừu tượng cho nhiều framework logging Java khác nhau (Logback, Log4j, JUL). Nó cho phép tách biệt mã ứng dụng khỏi triển khai logging cụ thể, giúp dễ dàng thay đổi framework mà không cần sửa đổi mã nghiệp vụ. Spring Boot sử dụng SLF4J với Logback làm triển khai mặc định.

### #78. Triển khai logging mặc định trong Spring Boot là gì?
**Mức độ:** `Junior`

Logback là triển khai logging mặc định trong Spring Boot. Được phát triển bởi người tạo ra Log4j, Logback mang lại hiệu năng tốt hơn, cấu hình linh hoạt hơn và khả năng tương thích native với SLF4J. Spring Boot tự động bao gồm nó thông qua spring-boot-starter-logging, một dependency bắc cầu của tất cả các web starter.

### #79. Làm thế nào để tạo một instance Logger với SLF4J trong một lớp Spring?
**Mức độ:** `Junior`

Phương pháp được khuyến nghị là LoggerFactory.getLogger(ClassName.class), tạo một logger dựa trên tên lớp đầy đủ. Điều này cho phép một hệ thống phân cấp logger nhất quán với các package Java và đơn giản hóa việc cấu hình theo package. Ngoài ra, Lombok cung cấp @Slf4j tự động tạo logger.

### #80. Các cấp độ log tiêu chuẩn trong SLF4J là gì, từ chi tiết nhất đến nghiêm trọng nhất?
**Mức độ:** `Junior`

Các cấp độ log của SLF4J là TRACE (chi tiết nhất, dùng cho gỡ lỗi chi tiết), DEBUG (thông tin gỡ lỗi), INFO (sự kiện thông tin chung), WARN (tình huống có thể gây vấn đề) và ERROR (lỗi cần được chú ý). Thiết lập một cấp độ sẽ tự động lọc các cấp độ thấp hơn, ví dụ INFO hiển thị INFO, WARN và ERROR nhưng ẩn TRACE và DEBUG.

### #81. Thuộc tính Spring Boot nào thiết lập cấp độ log cho một package cụ thể?
**Mức độ:** `Junior`

Spring Boot ánh xạ mỗi mục logging.level.<logger-name> thành cấp độ của logger đó, nên một tên package sẽ thiết lập cấp độ cho mọi logger nằm bên dưới nó. logging.group chỉ khai báo các nhóm logger có tên, debug=true chỉ nâng cấp độ cho một số logger cốt lõi được chọn, còn logging.pattern.level quyết định cách hiển thị phần văn bản của cấp độ.

### #82. Vai trò của Appender trong Logback là gì?
**Mức độ:** `Junior`

Appender là một thành phần chịu trách nhiệm ghi các sự kiện log đến một đích cụ thể (console, file, cơ sở dữ liệu, hệ thống từ xa). Logback cung cấp một số appender có sẵn: ConsoleAppender (console tiêu chuẩn), FileAppender (file đơn), RollingFileAppender (file có xoay vòng). Có thể cấu hình nhiều appender cùng lúc để ghi vào các đích khác nhau.

### #83. File cấu hình Logback nào được khuyến nghị cho Spring Boot để sử dụng các phần mở rộng của Spring?
**Mức độ:** `Junior`

logback-spring.xml cho phép bạn sử dụng các phần mở rộng của Spring như <springProfile> và <springProperty>. File logback.xml tiêu chuẩn được Logback tải quá sớm, trước khi Spring có thể kiểm soát việc khởi tạo log, nên không thể dùng các phần mở rộng đó trong file này. Tài liệu Spring Boot khuyến nghị dùng biến thể -spring bất cứ khi nào có thể.

### #84. Phân cấp logger trong Logback là gì?
**Mức độ:** `Junior`

Phân cấp logger tuân theo cấu trúc package Java: logger com.example.service kế thừa cấu hình từ logger com.example, vốn kế thừa từ com, và cuối cùng từ logger root. Phân cấp này cho phép cấu hình một mức log cho toàn bộ một package (ví dụ DEBUG cho com.example) và tự động áp dụng cho tất cả các sub-package trừ khi được ghi đè rõ ràng.

### #85. Làm thế nào để cấu hình log khác nhau dựa trên Spring profile (dev so với prod) với Logback?
**Mức độ:** `Junior`

Trong logback-spring.xml, sử dụng thẻ <springProfile name="dev"> cho phép định nghĩa cấu hình riêng cho profile dev (ví dụ log DEBUG ra console), trong khi <springProfile name="prod"> cấu hình cho production (ví dụ log INFO vào file có rotation). Cách tiếp cận này tránh việc trùng lặp file cấu hình và tập trung hóa việc quản lý log.

### #86. Lợi ích của RollingFileAppender so với FileAppender đơn giản là gì?
**Mức độ:** `Junior`

RollingFileAppender cho phép xoay vòng (rotation) tự động các file log dựa trên các tiêu chí có thể cấu hình (kích thước tối đa, rotation hằng ngày/hằng tháng) và giữ lại một số lượng file lịch sử có giới hạn. Điều này ngăn một file log duy nhất tăng trưởng vô hạn và làm đầy ổ đĩa. Ví dụ, bạn có thể cấu hình rotation hằng ngày và giữ lại 30 ngày lịch sử với nén gzip cho các file cũ.

### #87. Thuộc tính Spring Boot nào khiến ứng dụng ghi log vào một file cụ thể?
**Mức độ:** `Junior`

logging.file.name chỉ định chính xác file mà Spring Boot ghi vào, trong khi logging.file.path chỉ chỉ định một thư mục, nơi Spring Boot tạo spring.log. logging.config trỏ tới một file cấu hình Logback hoặc Log4j2, còn logging.pattern.file thiết lập định dạng dòng của output ghi ra file, chứ không phải vị trí của file.

### #88. Định dạng pattern điển hình để hiển thị ngày, log level, thread và thông điệp là gì?
**Mức độ:** `Junior`

Pattern %d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n hiển thị ngày đầy đủ kèm mili giây (%d), tên thread trong dấu ngoặc vuông ([%thread]), log level căn trái trên 5 ký tự (%-5level), tên logger được cắt còn 36 ký tự, thông điệp (%msg) và ký tự xuống dòng (%n). Định dạng này mang lại sự cân bằng tốt giữa khả năng đọc và lượng thông tin.

### #89. MDC (Mapped Diagnostic Context) trong SLF4J là gì?
**Mức độ:** `Junior`

MDC là một map thread-local cho phép lưu trữ thông tin ngữ cảnh (user ID, request ID, transaction ID) có thể truy cập trong tất cả các log của cùng một thread. Rất hữu ích để truy vết một request hoàn chỉnh trong các log phân tán: MDC.put("requestId", uuid) khi bắt đầu request, sau đó %X{requestId} trong pattern log. MDC phải được xóa khi kết thúc xử lý bằng MDC.clear().

### #90. Làm thế nào để triển khai logging bất đồng bộ với Logback nhằm cải thiện hiệu năng?
**Mức độ:** `Junior`

Sử dụng AsyncAppender bao bọc một appender hiện có: nó đặt các sự kiện log vào một hàng đợi nội bộ được xử lý bởi một thread riêng, giải phóng ngay lập tức thread của ứng dụng. Cấu hình: <appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender"><appender-ref ref="FILE" /></appender>. Cẩn thận với việc mất log khi hàng đợi đầy (cấu hình queueSize và discardingThreshold).

### #91. Structured logging là gì và tại sao nó quan trọng đối với các ứng dụng hiện đại?
**Mức độ:** `Junior`

Structured logging ghi mỗi sự kiện thành một bản ghi mà máy có thể đọc được, thường là JSON, với các trường được đặt tên như timestamp, level, logger và các giá trị MDC. Nhờ đó các công cụ như Elasticsearch có thể lập chỉ mục và lọc theo từng trường. Từ Spring Boot 3.4, tính năng này được tích hợp sẵn thông qua logging.structured.format.console và .file với ecs, gelf hoặc logstash.

### #92. Tại sao bạn nên ưu tiên logger.debug("User: {}", userId) hơn logger.debug("User: " + userId)?
**Mức độ:** `Junior`

Việc dùng placeholder {} với tham số giúp tránh việc nối chuỗi tốn kém khi cấp độ log bị tắt. Với logger.debug("User: " + userId), việc nối chuỗi được thực thi trước khi gọi ngay cả khi DEBUG đã tắt. Với logger.debug("User: {}", userId), SLF4J chỉ xây dựng chuỗi nếu DEBUG đang bật, giúp tiết kiệm CPU và GC. Ngoài ra, các tham số có sẵn cho structured logging.

### #93. Trong trường hợp nào nên dùng logger.isDebugEnabled() trước khi ghi một thông điệp?
**Mức độ:** `Junior`

Việc dùng logger.isDebugEnabled() chỉ cần thiết khi việc xây dựng thông điệp log tốn kém (vòng lặp, tính toán phức tạp, serialize JSON). Đối với các thông điệp đơn giản có placeholder, SLF4J đã tối ưu sẵn. Ví dụ hợp lý: if (logger.isDebugEnabled()) { logger.debug("Data: {}", expensiveSerialize(data)); }. Đối với logger.debug("User: {}", userId), việc kiểm tra này là không cần thiết vì SLF4J đã tránh việc xây dựng.

### #94. Làm thế nào để một ứng dụng Spring Boot xây dựng bằng các starter sử dụng Log4j2 để ghi log?
**Mức độ:** `Junior`

Tất cả các starter đều phụ thuộc vào spring-boot-starter-logging, vốn kéo theo Logback. Tài liệu Spring Boot nêu rằng khi dùng các starter, bạn phải loại trừ nó và thêm spring-boot-starter-log4j2 để thay thế. Việc thêm các jar Log4j2 hoặc một file log4j2.xml, hay trỏ logging.config tới một file như vậy, không loại bỏ được mặc định đó.

### #95. Theo mặc định, khi không có cấu hình logging nào, Spring Boot ghi log ra đâu?
**Mức độ:** `Junior`

Theo mặc định, Spring Boot chỉ ghi log ra console và không ghi tệp log nào cho đến khi logging.file.name hoặc logging.file.path được thiết lập. Mặc định nó ghi các thông điệp ERROR, WARN và INFO. spring.log chỉ là tên tệp được dùng khi logging.file.path chỉ định một thư mục.

### #96. Phương pháp tốt nhất để ghi log các exception trong Spring Boot là gì?
**Mức độ:** `Junior`

Sử dụng logger.error("Contextual message", exception) để ghi log toàn bộ stacktrace. Thông điệp nên mô tả bối cảnh nghiệp vụ ("Failed to process payment for order {}", orderId), không chỉ exception.getMessage(). Trong @ControllerAdvice, hãy ghi log exception một lần duy nhất với đầy đủ ngữ cảnh (userId, requestId từ MDC) trước khi trả lỗi về cho client. Tránh ghi log cùng một exception ở nhiều cấp độ (gây nhiễu log).
