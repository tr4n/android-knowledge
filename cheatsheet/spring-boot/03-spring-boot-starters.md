# 03. Spring Boot Starters

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#43** (`Junior`) — Spring Boot Starter là gì?
- **#44** (`Junior`) — Quy ước đặt tên cho các starter chính thức của Spring Boot là gì?
- **#45** (`Junior`) — Vai trò của spring-boot-starter-parent trong một dự án là gì?
- **#46** (`Junior`) — Dependency bắc cầu (transitive) trong một starter là gì?
- **#47** (`Junior`) — Nên dùng starter nào cho một REST API trên servlet stack trong Spring Boot 4?
- **#48** (`Junior`) — Nên dùng starter nào để tương tác với cơ sở dữ liệu quan hệ thông qua JPA?
- **#49** (`Junior`) — Nên thêm starter nào để bảo mật một ứng dụng Spring Boot?
- **#50** (`Junior`) — Starter nào được khuyến nghị để viết unit test và integration test?
- **#51** (`Junior`) — Starter nào cho phép giám sát và quản lý một ứng dụng trong môi trường production?
- **#52** (`Junior`) — Sự khác biệt chính giữa spring-boot-starter-webmvc và spring-boot-starter-webflux là gì?
- **#53** (`Junior`) — Làm thế nào để thay thế Tomcat bằng Jetty trong spring-boot-starter-webmvc?
- **#54** (`Junior`) — Framework logging mặc định được bao gồm trong các starter Spring Boot là gì?
- **#55** (`Junior`) — Tại sao nên tránh chỉ định phiên bản của các dependency được Spring Boot quản lý?
- **#56** (`Junior`) — Sử dụng starter nào để tương tác với cơ sở dữ liệu MongoDB?
- **#57** (`Junior`) — Một custom starter làm cách nào để Spring Boot nạp lớp auto-configuration của nó?
- **#58** (`Junior`) — Làm thế nào để loại trừ một dependency cụ thể khỏi một starter?
- **#59** (`Junior`) — Điều gì xảy ra khi cả spring-boot-starter-webmvc và spring-boot-starter-webflux đều có trên classpath?
- **#60** (`Junior`) — Làm thế nào để dùng các phiên bản dependency do Spring Boot quản lý khi dự án Maven của bạn đã có một parent POM khác?

---

## Câu hỏi & Câu trả lời nhanh

### #43. Spring Boot Starter là gì?
**Mức độ:** `Junior`

Starter là một bộ mô tả phụ thuộc kéo vào một tập thư viện tương thích, đã được kiểm thử cùng nhau, cho một trường hợp sử dụng, để bạn không phải tự đi tìm từng phụ thuộc và phiên bản của nó. Ví dụ, spring-boot-starter-webmvc mang theo Spring MVC và một máy chủ Tomcat nhúng chỉ với một khai báo duy nhất.

### #44. Quy ước đặt tên cho các starter chính thức của Spring Boot là gì?
**Mức độ:** `Junior`

Tất cả các starter chính thức của Spring Boot đều tuân theo quy ước đặt tên spring-boot-starter-*, trong đó dấu hoa thị đại diện cho loại ứng dụng hoặc chức năng. Quy ước này cho phép phân biệt ngay lập tức các starter chính thức do nhóm Spring Boot duy trì với các starter của bên thứ ba do cộng đồng tạo ra, vốn sử dụng mẫu ngược lại *-spring-boot-starter. Sự phân biệt này quan trọng đối với độ tin cậy và tính tương thích. Ví dụ chính thức: spring-boot-starter-web, spring-boot-starter-data-jpa, spring-boot-starter-security.

### #45. Vai trò của spring-boot-starter-parent trong một dự án là gì?
**Mức độ:** `Junior`

spring-boot-starter-parent là một POM cha của Maven cung cấp việc quản lý phiên bản tập trung cho tất cả các dependency của Spring Boot và các thư viện bên thứ ba tương thích. Nó cũng định nghĩa các cấu hình Maven mặc định như mã hóa UTF-8, phiên bản Java và các build plugin. Nhờ đó, không cần phải chỉ định phiên bản cho các dependency được quản lý, điều này đảm bảo tính tương thích và đơn giản hóa việc bảo trì.

### #46. Dependency bắc cầu (transitive) trong một starter là gì?
**Mức độ:** `Junior`

Dependency bắc cầu là các thư viện được yêu cầu bởi các dependency trực tiếp của starter. Khi một starter khai báo một dependency, Maven hoặc Gradle sẽ tự động tải về tất cả các dependency bắc cầu của nó. Ví dụ, spring-boot-starter-web khai báo spring-web là một dependency trực tiếp, mà bản thân spring-web lại cần spring-core và spring-beans làm dependency bắc cầu. Starter tự động quản lý toàn bộ chuỗi dependency này.

### #47. Nên dùng starter nào cho một REST API trên servlet stack trong Spring Boot 4?
**Mức độ:** `Junior`

Từ Spring Boot 4, spring-boot-starter-webmvc là starter cho Spring MVC với Tomcat nhúng, tức servlet stack dùng cho các REST APIs cổ điển; spring-boot-starter-web là tên cũ của nó và đã bị deprecated. Starter tomcat chỉ cung cấp máy chủ, webflux nhắm tới reactive stack, còn webservices dành cho Spring Web Services, không phải cho các REST controller.

### #48. Nên dùng starter nào để tương tác với cơ sở dữ liệu quan hệ thông qua JPA?
**Mức độ:** `Junior`

spring-boot-starter-data-jpa mang theo Spring Data JPA, Hibernate làm JPA provider mặc định và connection pool HikariCP, đồng thời tự động cấu hình JPA và các repository của Spring Data. Bạn vẫn phải thêm driver JDBC cho cơ sở dữ liệu của mình, chẳng hạn org.postgresql:postgresql hoặc com.mysql:mysql-connector-j.

### #49. Nên thêm starter nào để bảo mật một ứng dụng Spring Boot?
**Mức độ:** `Junior`

spring-boot-starter-security tích hợp Spring Security. Khi bạn không có cấu hình riêng, nó bảo vệ mọi endpoint bằng form login hoặc HTTP Basic tùy theo request, giữ bật cơ chế bảo vệ CSRF và tạo một user tên là user với mật khẩu ngẫu nhiên được ghi ra log khi khởi động. Khai báo một bean SecurityFilterChain sẽ thay thế cấu hình bảo mật web mặc định đó.

### #50. Starter nào được khuyến nghị để viết unit test và integration test?
**Mức độ:** `Junior`

spring-boot-starter-test gói gọn các thư viện kiểm thử thông dụng: JUnit Jupiter, Mockito, AssertJ, Hamcrest, JSONassert, JsonPath và Spring Test cùng phần hỗ trợ kiểm thử của Spring Boot. Starter này được khai báo với scope test nên không thành phần nào của nó được đóng gói cùng ứng dụng. Spring Boot 4 còn cung cấp các test starter theo từng công nghệ, chẳng hạn spring-boot-starter-webmvc-test.

### #51. Starter nào cho phép giám sát và quản lý một ứng dụng trong môi trường production?
**Mức độ:** `Junior`

spring-boot-starter-actuator thêm các endpoint dành cho production như health, metrics, info và env, đồng thời tự động cấu hình Micrometer cho các metric. Theo mặc định chỉ /actuator/health được expose qua HTTP; các endpoint khác được expose thông qua management.endpoints.web.exposure.include. Đây là nền tảng cho health check, Kubernetes probe và việc giám sát.

### #52. Sự khác biệt chính giữa spring-boot-starter-webmvc và spring-boot-starter-webflux là gì?
**Mức độ:** `Junior`

spring-boot-starter-webmvc, trước đây là spring-boot-starter-web, sử dụng Spring MVC với mô hình blocking, mỗi request một thread, chạy trên Tomcat. spring-boot-starter-webflux sử dụng Spring WebFlux với mô hình reactive non-blocking chạy trên Reactor Netty, được thiết kế để phục vụ nhiều kết nối đồng thời với ít thread. Spring MVC vẫn là lựa chọn thông dụng cho phần lớn các ứng dụng.

### #53. Làm thế nào để thay thế Tomcat bằng Jetty trong spring-boot-starter-webmvc?
**Mức độ:** `Junior`

Starter webmvc kéo theo spring-boot-starter-tomcat. Cách chuyển đổi được tài liệu hướng dẫn là hoán đổi dependency đó: loại trừ spring-boot-starter-tomcat (exclusions trong Maven, exclude trong Gradle) và thêm spring-boot-starter-jetty, vì webmvc không mang theo máy chủ nào khác. spring.main.web-application-type xác định loại ứng dụng, không phải máy chủ.

### #54. Framework logging mặc định được bao gồm trong các starter Spring Boot là gì?
**Mức độ:** `Junior`

Logback là framework logging mặc định trong tất cả các starter Spring Boot thông qua spring-boot-starter-logging. Nó được tự động bao gồm dưới dạng dependency bắc cầu và cung cấp cấu hình mặc định được tối ưu hóa với log hiển thị màu trên console. Spring Boot sử dụng SLF4J làm lớp facade cho logging, giúp dễ dàng chuyển đổi triển khai sang Log4j2 bằng cách loại trừ spring-boot-starter-logging và thêm spring-boot-starter-log4j2.

### #55. Tại sao nên tránh chỉ định phiên bản của các dependency được Spring Boot quản lý?
**Mức độ:** `Junior`

Spring Boot tự động quản lý phiên bản của hàng trăm thư viện tương thích và được kiểm thử cùng nhau trong BOM (Bill of Materials) của starter-parent. Việc chỉ định phiên bản thủ công có thể tạo ra xung đột về tương thích, gây ra những lỗi khó nhận biết liên quan đến sự không tương thích giữa các phiên bản, và ngăn việc hưởng lợi từ các bản cập nhật bảo mật khi nâng cấp Spring Boot. Nên tin tưởng vào các phiên bản được quản lý và chỉ chỉ định phiên bản cho những thư viện không được Spring Boot quản lý.

### #56. Sử dụng starter nào để tương tác với cơ sở dữ liệu MongoDB?
**Mức độ:** `Junior`

spring-boot-starter-data-mongodb là starter phù hợp để làm việc với MongoDB. Nó bao gồm driver Java của MongoDB, Spring Data MongoDB để đơn giản hóa các thao tác CRUD thông qua repository, và tự động cấu hình MongoTemplate cùng các kết nối. Không nên nhầm lẫn với spring-boot-starter-data-jpa, vốn dành riêng cho cơ sở dữ liệu quan hệ qua JPA/Hibernate. Vì MongoDB là cơ sở dữ liệu NoSQL hướng tài liệu, nó cần một starter chuyên dụng với các lớp trừu tượng phù hợp.

### #57. Một custom starter làm cách nào để Spring Boot nạp lớp auto-configuration của nó?
**Mức độ:** `Junior`

Spring Boot chỉ nạp các lớp auto-configuration khi chúng được liệt kê trong tệp META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports của jar, mỗi dòng một lớp. Chúng không bao giờ được là đối tượng của component scanning. Spring Boot 2 dùng một mục EnableAutoConfiguration trong spring.factories; tài liệu hiện tại chỉ mô tả tệp imports.

### #58. Làm thế nào để loại trừ một dependency cụ thể khỏi một starter?
**Mức độ:** `Junior`

Để loại trừ một dependency bắc cầu khỏi một starter, hãy dùng thẻ exclusions trong Maven với groupId và artifactId của dependency cần loại trừ, hoặc exclude trong Gradle. Kỹ thuật này rất cần thiết để giải quyết xung đột phiên bản giữa các thư viện, thay thế một triển khai bằng một lựa chọn phù hợp hơn, hoặc giảm kích thước sản phẩm bằng cách loại bỏ các thư viện không dùng đến. Các trường hợp sử dụng phổ biến: loại trừ Logback để dùng Log4j2, loại trừ Tomcat để dùng Jetty, hoặc loại bỏ một dependency có vấn đề gây xung đột classpath.

### #59. Điều gì xảy ra khi cả spring-boot-starter-webmvc và spring-boot-starter-webflux đều có trên classpath?
**Mức độ:** `Junior`

Khi có cả hai starter, Spring Boot tự động cấu hình Spring MVC, vì nhiều nhóm thêm starter WebFlux vào một ứng dụng MVC chỉ để dùng WebClient reactive. Để buộc dùng reactive stack, hãy gọi setWebApplicationType(WebApplicationType.REACTIVE) trên SpringApplication trước khi chạy nó.

### #60. Làm thế nào để dùng các phiên bản dependency do Spring Boot quản lý khi dự án Maven của bạn đã có một parent POM khác?
**Mức độ:** `Junior`

Spring Boot công bố các phiên bản đã được chọn lọc của mình dưới dạng một BOM, spring-boot-dependencies. Import BOM này trong dependencyManagement với type pom và scope import sẽ cho cùng cơ chế quản lý phiên bản như parent, rất hữu ích khi dự án đã có parent POM riêng. Parent chỉ bổ sung thêm các thiết lập mặc định cho plugin và build.
