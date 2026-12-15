# 02. Spring Boot Auto-Configuration

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#23** (`Junior`) — Tự động cấu hình trong Spring Boot là gì?
- **#24** (`Junior`) — Annotation nào kích hoạt tự động cấu hình trong Spring Boot?
- **#25** (`Junior`) — Annotation @SpringBootApplication kết hợp những gì?
- **#26** (`Junior`) — Làm thế nào để loại trừ một tự động cấu hình cụ thể?
- **#27** (`Junior`) — Mục đích của @ConditionalOnClass là gì?
- **#28** (`Junior`) — Tại sao lớp @SpringBootApplication thường được đặt trong package gốc?
- **#29** (`Junior`) — Mục đích của @ConditionalOnMissingBean là gì?
- **#30** (`Junior`) — Làm thế nào để bật chế độ debug cho tự động cấu hình?
- **#31** (`Junior`) — Tệp nào đăng ký các lớp tự động cấu hình?
- **#32** (`Junior`) — Spring Boot Starter là gì?
- **#33** (`Junior`) — Điều gì xảy ra khi định nghĩa thủ công một bean được tự động cấu hình?
- **#34** (`Junior`) — Mục đích của @ConditionalOnProperty là gì?
- **#35** (`Junior`) — Annotation nào đánh dấu một lớp tự động cấu hình tùy chỉnh?
- **#36** (`Junior`) — Làm thế nào để kiểm soát thứ tự của tự động cấu hình?
- **#37** (`Junior`) — Lợi thế chính của tự động cấu hình so với XML là gì?
- **#38** (`Junior`) — Làm thế nào để vô hiệu hóa hoàn toàn tự động cấu hình?
- **#39** (`Junior`) — Sự khác biệt giữa @Configuration và @AutoConfiguration?
- **#40** (`Junior`) — Tại sao sử dụng @ConditionalOnBean?
- **#41** (`Junior`) — Actuator hỗ trợ tự động cấu hình như thế nào?
- **#42** (`Junior`) — Thực hành tốt nhất cho tự động cấu hình có thể tái sử dụng?

---

## Câu hỏi & Câu trả lời nhanh

### #23. Tự động cấu hình trong Spring Boot là gì?
**Mức độ:** `Junior`

Tự động cấu hình sẽ tự động cấu hình các bean của Spring dựa trên các dependency có trong classpath. Ví dụ, nếu spring-boot-starter-data-jpa có mặt, Spring Boot sẽ tự động cấu hình DataSource, EntityManagerFactory và TransactionManager. Điều này giúp giảm đáng kể cấu hình thủ công cần thiết.

### #24. Annotation nào kích hoạt tự động cấu hình trong Spring Boot?
**Mức độ:** `Junior`

@EnableAutoConfiguration bật cơ chế tự động cấu hình, cơ chế này nạp các lớp ứng viên do các thư viện trên classpath đăng ký và chỉ giữ lại những lớp có điều kiện được thỏa mãn. Annotation này hiếm khi được viết thủ công vì @SpringBootApplication đã bao gồm nó. @AutoConfigurationPackage chỉ ghi nhận một package, còn @ConfigurationProperties dùng để bind các thiết lập.

### #25. Annotation @SpringBootApplication kết hợp những gì?
**Mức độ:** `Junior`

@SpringBootApplication là một annotation tổng hợp kết hợp ba annotation thiết yếu: @Configuration (khai báo một lớp cấu hình), @EnableAutoConfiguration (kích hoạt tự động cấu hình) và @ComponentScan (quét các component trong package hiện tại). Điều này tránh phải khai báo ba annotation này riêng lẻ.

### #26. Làm thế nào để loại trừ một tự động cấu hình cụ thể?
**Mức độ:** `Junior`

Thuộc tính exclude của @SpringBootApplication (hoặc excludeName, hoặc thuộc tính spring.autoconfigure.exclude) ngăn một lớp tự động cấu hình cụ thể được áp dụng. Các bộ lọc component scan không có tác dụng vì các lớp tự động cấu hình không bao giờ được quét, còn lazy initialization chỉ trì hoãn việc tạo bean.

### #27. Mục đích của @ConditionalOnClass là gì?
**Mức độ:** `Junior`

@ConditionalOnClass chỉ kích hoạt một cấu hình nếu một lớp cụ thể có mặt trong classpath. Ví dụ, @ConditionalOnClass(DataSource.class) chỉ kích hoạt cấu hình nếu lớp DataSource khả dụng. Điều này cho phép Spring Boot điều chỉnh cấu hình của nó theo các dependency hiện có.

### #28. Tại sao lớp @SpringBootApplication thường được đặt trong package gốc?
**Mức độ:** `Junior`

@SpringBootApplication bao gồm @ComponentScan không chỉ định base package, nên Spring quét package của lớp main và các package con của nó. Chính package này cũng được @AutoConfigurationPackage ghi nhận cho các tính năng như quét entity JPA. Các lớp nằm ngoài cây package đó sẽ không được phát hiện, trừ khi cấu hình quét một cách tường minh.

### #29. Mục đích của @ConditionalOnMissingBean là gì?
**Mức độ:** `Junior`

@ConditionalOnMissingBean chỉ tạo một bean nếu nó chưa tồn tại trong context của Spring. Điều này cho phép tự động cấu hình cung cấp một triển khai mặc định trong khi vẫn cho phép người dùng thay thế nó bằng cách định nghĩa bean của riêng họ. Đây là một pattern thiết yếu cho các cấu hình mặc định có thể ghi đè.

### #30. Làm thế nào để bật chế độ debug cho tự động cấu hình?
**Mức độ:** `Junior`

Khởi chạy với --debug, hoặc đặt debug=true, sẽ bật log debug cho các logger cốt lõi và in ra báo cáo điều kiện: các khớp tích cực, các khớp tiêu cực và lý do của từng quyết định. Kích hoạt một profile tên debug không có tác dụng gì đặc biệt, còn log-startup-info chỉ ghi log các thông tin khởi động cơ bản.

### #31. Tệp nào đăng ký các lớp tự động cấu hình?
**Mức độ:** `Junior`

Spring Boot đọc META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports, mỗi dòng là tên đầy đủ của một lớp. Cách đăng ký cũ qua spring.factories không còn được dùng cho tự động cấu hình, còn spring-autoconfigure-metadata.properties chỉ chứa metadata về điều kiện, dùng để lọc các ứng viên nhanh hơn.

### #32. Spring Boot Starter là gì?
**Mức độ:** `Junior`

Starter là một dependency Maven hoặc Gradle duy nhất mang theo một tập hợp thư viện nhất quán, với các phiên bản tương thích với nhau. Ví dụ, spring-boot-starter-webmvc mang theo Spring MVC và một server Tomcat nhúng. Chính các thư viện mà nó đưa vào classpath là thứ kích hoạt tự động cấu hình tương ứng.

### #33. Điều gì xảy ra khi định nghĩa thủ công một bean được tự động cấu hình?
**Mức độ:** `Junior`

Bean được định nghĩa thủ công thường thay thế tự động cấu hình nhờ @ConditionalOnMissingBean được sử dụng trong các lớp tự động cấu hình. Spring phát hiện bean tùy chỉnh và không áp dụng tự động cấu hình tương ứng. Điều này cho phép dễ dàng ghi đè các cấu hình mặc định mà không cần vô hiệu hóa hoàn toàn tự động cấu hình.

### #34. Mục đích của @ConditionalOnProperty là gì?
**Mức độ:** `Junior`

@ConditionalOnProperty chỉ kích hoạt một cấu hình nếu một thuộc tính cụ thể có giá trị mong đợi. Ví dụ, @ConditionalOnProperty(name = "app.feature.enabled", havingValue = "true") chỉ kích hoạt cấu hình nếu app.feature.enabled=true trong application.properties. Điều này cho phép bật/tắt các tính năng thông qua cấu hình.

### #35. Annotation nào đánh dấu một lớp tự động cấu hình tùy chỉnh?
**Mức độ:** `Junior`

Spring Boot yêu cầu các lớp tự động cấu hình tùy chỉnh mang @AutoConfiguration, bản thân annotation này được meta-annotate với @Configuration. @EnableAutoConfiguration chỉ bật cơ chế này cho một ứng dụng, @SpringBootConfiguration đánh dấu cấu hình chính của ứng dụng, còn @AutoConfigurationPackage ghi nhận một package để quét entity.

### #36. Làm thế nào để kiểm soát thứ tự của tự động cấu hình?
**Mức độ:** `Junior`

Dùng @AutoConfigureBefore và @AutoConfigureAfter, hoặc các thuộc tính before và after của @AutoConfiguration, để sắp thứ tự các tự động cấu hình với nhau. Thứ tự này chỉ ảnh hưởng đến thứ tự đăng ký các bean definition. @DependsOn thay đổi thời điểm tạo bean, chứ không thay đổi thời điểm một tự động cấu hình được áp dụng.

### #37. Lợi thế chính của tự động cấu hình so với XML là gì?
**Mức độ:** `Junior`

Tự động cấu hình loại bỏ mã boilerplate bằng cách khai báo các bean mặc định hợp lý dựa trên những gì có trong classpath, đồng thời vẫn cho phép ghi đè chúng bằng các bean tự định nghĩa. Nó vẫn tạo các bean khi khởi động bên trong một ApplicationContext và không thay thế việc quét component cho các lớp của chính ứng dụng.

### #38. Làm thế nào để vô hiệu hóa hoàn toàn tự động cấu hình?
**Mức độ:** `Junior`

Thay thế @SpringBootApplication chỉ bằng @Configuration + @ComponentScan, bỏ qua @EnableAutoConfiguration. Tuy nhiên, vô hiệu hóa hoàn toàn tự động cấu hình là hiếm vì nó làm mất đi lợi thế chính của Spring Boot. Thông thường, loại trừ các cấu hình cụ thể bằng thuộc tính exclude được ưa chuộng hơn.

### #39. Sự khác biệt giữa @Configuration và @AutoConfiguration?
**Mức độ:** `Junior`

Một lớp @AutoConfiguration được liệt kê trong tệp AutoConfiguration.imports dưới META-INF/spring và không bao giờ được để component scan phát hiện. Một lớp @Configuration thông thường thuộc về ứng dụng và được @ComponentScan phát hiện. @AutoConfiguration được meta-annotate với @Configuration, nên vẫn có thể khai báo các phương thức @Bean.

### #40. Tại sao sử dụng @ConditionalOnBean?
**Mức độ:** `Junior`

@ConditionalOnBean kích hoạt một cấu hình chỉ khi một bean cụ thể đã tồn tại trong context. Điều này cho phép tạo các bean phụ thuộc vào các bean khác, đảm bảo các dependency hiện diện. Ví dụ, cấu hình một dịch vụ cache chỉ khi một CacheManager tồn tại. Đây là điều ngược lại với @ConditionalOnMissingBean.

### #41. Actuator hỗ trợ tự động cấu hình như thế nào?
**Mức độ:** `Junior`

Spring Boot Actuator cung cấp endpoint /actuator/conditions liệt kê tất cả các tự động cấu hình đã được đánh giá, trạng thái của chúng (matched/not matched) và các lý do. Điều này giúp việc debug dễ dàng hơn bằng cách hiển thị chính xác lý do một cấu hình được kích hoạt hay không. Điều này chi tiết và có cấu trúc hơn so với chế độ --debug đơn giản.

### #42. Thực hành tốt nhất cho tự động cấu hình có thể tái sử dụng?
**Mức độ:** `Junior`

Tạo một module riêng biệt (starter) với một lớp @AutoConfiguration sử dụng các annotation điều kiện (@ConditionalOnClass, @ConditionalOnMissingBean). Đăng ký lớp trong META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports và cung cấp các thuộc tính thông qua @ConfigurationProperties để tùy chỉnh. Điều này cho phép phân phối một cấu hình có thể tái sử dụng được kích hoạt tự động.
