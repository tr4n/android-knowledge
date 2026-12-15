# 04. Application Properties & YAML

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 16 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#61** (`Junior`) — Sự khác biệt chính giữa application.properties và application.yml trong Spring Boot là gì?
- **#62** (`Junior`) — Thuộc tính nào cho phép thay đổi cổng của server nhúng trong Spring Boot?
- **#63** (`Junior`) — Đoạn YAML nào đặt đúng spring.datasource.url cho một cơ sở dữ liệu PostgreSQL cục bộ bằng các khóa lồng nhau?
- **#64** (`Junior`) — Làm thế nào để kích hoạt profile 'dev' khi khởi động một ứng dụng Spring Boot?
- **#65** (`Junior`) — Annotation nào cho phép tiêm một thuộc tính cấu hình vào một Spring bean?
- **#66** (`Junior`) — Thứ tự ưu tiên của các nguồn cấu hình trong Spring Boot (từ cao nhất đến thấp nhất) là gì?
- **#67** (`Junior`) — Bạn thường đặt những thuộc tính nào để kết nối một ứng dụng Spring Boot với một cơ sở dữ liệu PostgreSQL bên ngoài?
- **#68** (`Junior`) — Sự khác biệt giữa @Value và @ConfigurationProperties khi tiêm thuộc tính là gì?
- **#69** (`Junior`) — Làm thế nào để sử dụng placeholder để tham chiếu đến một property khác trong application.properties?
- **#70** (`Junior`) — Làm thế nào để định nghĩa cấu hình riêng cho profile 'prod' với các tệp riêng biệt?
- **#71** (`Junior`) — Làm thế nào để đưa cấu hình Spring Boot ra bên ngoài JAR nhằm tạo thuận lợi cho việc triển khai?
- **#72** (`Junior`) — Làm thế nào để cấu hình mức log cho một package cụ thể trong application.properties?
- **#73** (`Junior`) — Làm thế nào để bật xác thực tự động các thuộc tính với @ConfigurationProperties?
- **#74** (`Junior`) — 'Relaxed binding' trong Spring Boot là gì và nó hoạt động như thế nào?
- **#75** (`Junior`) — Làm thế nào để vô hiệu hóa một auto-configuration cụ thể qua application.properties?
- **#76** (`Junior`) — Làm thế nào để sử dụng nhiều tài liệu YAML trong một tệp application.yml duy nhất?

---

## Câu hỏi & Câu trả lời nhanh

### #61. Sự khác biệt chính giữa application.properties và application.yml trong Spring Boot là gì?
**Mức độ:** `Junior`

Cả hai tệp đều được dùng để cấu hình Spring Boot, nhưng sử dụng các định dạng khác nhau. Định dạng YAML (.yml) cho phép cấu trúc phân cấp với thụt lề, giúp dễ đọc hơn đối với các cấu hình phức tạp. Định dạng properties (.properties) sử dụng cú pháp key=value phẳng. Spring Boot tự động nạp một trong hai, với ưu tiên cho .properties nếu cả hai cùng tồn tại.

### #62. Thuộc tính nào cho phép thay đổi cổng của server nhúng trong Spring Boot?
**Mức độ:** `Junior`

server.port đặt cổng HTTP của server nhúng (Tomcat hoặc Jetty) và mặc định là 8080. Thuộc tính này có thể được đặt trong application.properties (server.port=9000), trong YAML, dưới dạng đối số dòng lệnh (--server.port=9000), dưới dạng system property (-Dserver.port=9000) hoặc qua biến môi trường SERVER_PORT.

### #63. Đoạn YAML nào đặt đúng spring.datasource.url cho một cơ sở dữ liệu PostgreSQL cục bộ bằng các khóa lồng nhau?
**Mức độ:** `Junior`

YAML biến mỗi dấu chấm trong tên thuộc tính thành một cấp lồng nhau, thụt lề bằng dấu cách. Tab bị cấm khi thụt lề trong YAML, một dòng không thụt lề sẽ bắt đầu một khóa cấp cao nhất mới, và url = value là cú pháp properties mà YAML đọc như văn bản thuần. Spring Boot làm phẳng YAML thành các khóa có dấu chấm, nên một khóa phẳng spring.datasource.url cũng hoạt động, nhưng dạng lồng nhau mới là cách viết thông thường.

### #64. Làm thế nào để kích hoạt profile 'dev' khi khởi động một ứng dụng Spring Boot?
**Mức độ:** `Junior`

spring.profiles.active kích hoạt một hoặc nhiều profile, và khi đó Spring Boot nạp thêm application-{profile}.properties hoặc .yml. Thuộc tính này có thể được truyền dưới dạng đối số dòng lệnh (--spring.profiles.active=dev), system property (-Dspring.profiles.active=dev) hoặc biến môi trường SPRING_PROFILES_ACTIVE. @Profile là một annotation Java đặt trên bean, không phải một thuộc tính.

### #65. Annotation nào cho phép tiêm một thuộc tính cấu hình vào một Spring bean?
**Mức độ:** `Junior`

@Value phân giải một placeholder ${...} dựa trên Environment và tiêm kết quả vào một field, tham số constructor hoặc tham số method, với giá trị mặc định tùy chọn như ${property.name:defaultValue}. @Inject và @Bean không hỗ trợ placeholder, còn @Configuration chỉ đánh dấu một lớp khai báo các bean.

### #66. Thứ tự ưu tiên của các nguồn cấu hình trong Spring Boot (từ cao nhất đến thấp nhất) là gì?
**Mức độ:** `Junior`

Spring Boot sử dụng một thứ tự ưu tiên chính xác để phân giải các thuộc tính. Các đối số dòng lệnh có mức ưu tiên cao nhất, tiếp theo là các thuộc tính hệ thống Java, rồi đến các biến môi trường OS, và cuối cùng là các tệp application.properties/yml. Thứ tự này cho phép dễ dàng ghi đè cấu hình cho các môi trường khác nhau mà không cần thay đổi mã. Các thuộc tính @PropertySource có mức ưu tiên thấp hơn application.properties.

### #67. Bạn thường đặt những thuộc tính nào để kết nối một ứng dụng Spring Boot với một cơ sở dữ liệu PostgreSQL bên ngoài?
**Mức độ:** `Junior`

Auto-configuration của DataSource đọc spring.datasource.url cùng thông tin đăng nhập từ username và password; lớp driver được suy ra từ URL JDBC và HikariCP là pool mặc định. spring.jpa.* tinh chỉnh Hibernate và spring.sql.init.* điều khiển các script SQL: không cái nào cho Spring Boot biết cơ sở dữ liệu nằm ở đâu.

### #68. Sự khác biệt giữa @Value và @ConfigurationProperties khi tiêm thuộc tính là gì?
**Mức độ:** `Junior`

@Value tiêm một thuộc tính duy nhất thông qua ${...} và phù hợp với các trường hợp đơn giản. @ConfigurationProperties ánh xạ một nhóm thuộc tính vào một POJO với tiền tố chung, hỗ trợ xác thực JSR-303 (@NotNull, @Min, v.v.), định kiểu mạnh và khả năng kiểm thử tốt hơn. Đối với cấu hình phức tạp (ví dụ: spring.datasource.*), @ConfigurationProperties được khuyến nghị vì nó tập trung hóa cấu hình, tạo thuận lợi cho việc xác thực và tránh lặp lại @Value ở khắp nơi.

### #69. Làm thế nào để sử dụng placeholder để tham chiếu đến một property khác trong application.properties?
**Mức độ:** `Junior`

Cú pháp ${property.name} cho phép tham chiếu đến một property khác hoặc biến môi trường. Spring giải quyết các placeholder này khi khởi động. Giá trị mặc định có thể được định nghĩa với ${property.name:defaultValue}. Kỹ thuật này tránh trùng lặp giá trị và cho phép tạo URL hoặc đường dẫn một cách động. Placeholder cũng có thể tham chiếu đến biến hệ thống (${user.home}) hoặc biến môi trường (${HOME}).

### #70. Làm thế nào để định nghĩa cấu hình riêng cho profile 'prod' với các tệp riêng biệt?
**Mức độ:** `Junior`

Spring Boot tự động tải các tệp application-{profile}.properties hoặc application-{profile}.yml bên cạnh tệp cơ sở. Các property từ tệp riêng của profile sẽ ghi đè lên các property của tệp cơ sở. Cách tiếp cận này cho phép phân tách rõ ràng các cấu hình theo môi trường (dev, test, prod) mà không cần sao chép toàn bộ cấu hình. Tệp cơ sở chứa các property chung, các tệp profile chứa các đặc thù.

### #71. Làm thế nào để đưa cấu hình Spring Boot ra bên ngoài JAR nhằm tạo thuận lợi cho việc triển khai?
**Mức độ:** `Junior`

Ngoài các tệp được đóng gói trong jar, Spring Boot còn tải application.properties hoặc .yml từ thư mục hiện tại, thư mục con config/ của nó và các thư mục con trực tiếp của config/. Các tệp bên ngoài này ghi đè lên các tệp đã đóng gói, nhờ đó bạn thay đổi cấu hình mà không cần build lại. spring.config.location hoặc spring.config.additional-location trỏ tới các đường dẫn khác.

### #72. Làm thế nào để cấu hình mức log cho một package cụ thể trong application.properties?
**Mức độ:** `Junior`

Property logging.level.{package}={level} cấu hình mức log cho một package hoặc class cụ thể. Các mức khả dụng là TRACE, DEBUG, INFO, WARN, ERROR, FATAL, OFF. Spring Boot sử dụng Logback theo mặc định. Có thể cấu hình mức root (logging.level.root=WARN) và các mức riêng theo từng package (logging.level.com.myapp.service=DEBUG). Điều này cho phép debug có mục tiêu mà không làm ngập log bằng những thông tin vô ích.

### #73. Làm thế nào để bật xác thực tự động các thuộc tính với @ConfigurationProperties?
**Mức độ:** `Junior`

Để bật xác thực JSR-303 trên một lớp @ConfigurationProperties, hãy thêm @Validated ở cấp lớp và sử dụng các annotation xác thực (@NotNull, @Min, @Max, @Pattern, v.v.) trên các trường. Spring Boot tự động xác thực các thuộc tính khi khởi động và thất bại nếu các ràng buộc không được đáp ứng. Điều này đảm bảo cấu hình đúng trước khi ứng dụng khởi động, tránh các lỗi runtime khó gỡ lỗi.

### #74. 'Relaxed binding' trong Spring Boot là gì và nó hoạt động như thế nào?
**Mức độ:** `Junior`

Relaxed binding cho phép @ConfigurationProperties khớp một khóa được viết dưới nhiều dạng: my.first-name (kebab case, được khuyến nghị trong tệp), my.firstName, my.first_name và biến môi trường MY_FIRSTNAME đều ánh xạ tới trường firstName. Nó không nới lỏng việc xác thực, không chuyển đổi các giá trị không hợp lệ và không đoán các khóa viết sai chính tả. @Value chỉ hỗ trợ một phần, thông qua các placeholder dạng kebab case.

### #75. Làm thế nào để vô hiệu hóa một auto-configuration cụ thể qua application.properties?
**Mức độ:** `Junior`

Spring Boot 4 tách auto-configuration thành các module theo từng công nghệ, nên DataSourceAutoConfiguration giờ nằm trong org.springframework.boot.jdbc.autoconfigure. spring.autoconfigure.exclude nhận một danh sách tên lớp đầy đủ (fully qualified) phân tách bằng dấu phẩy và hoạt động mà không cần biên dịch lại. spring.sql.init.mode chỉ điều khiển các script SQL, còn lazy initialization trì hoãn việc khởi tạo bean chứ không loại trừ chúng.

### #76. Làm thế nào để sử dụng nhiều tài liệu YAML trong một tệp application.yml duy nhất?
**Mức độ:** `Junior`

YAML hỗ trợ nhiều tài liệu được phân tách bằng ba dấu gạch ngang (---). Trong Spring Boot, mỗi tài liệu có thể định nghĩa spring.config.activate.on-profile để điều kiện hóa việc kích hoạt của nó. Điều này cho phép nhóm tất cả cấu hình cho tất cả profile trong một tệp application.yml duy nhất thay vì tạo application-dev.yml, application-prod.yml, v.v. Tài liệu không có profile đóng vai trò là cấu hình cơ sở. Cách tiếp cận này đơn giản hóa việc quản lý nhưng có thể làm cho tệp trở nên lớn.
