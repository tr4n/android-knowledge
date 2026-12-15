# 12. Kiến thức cơ bản về Spring Data JPA

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#222** (`Mid-level`) — JPA (Java Persistence API) là gì?
- **#223** (`Mid-level`) — Lợi thế chính của việc sử dụng JPA so với JDBC thuần là gì?
- **#224** (`Mid-level`) — Vai trò chính của EntityManager trong JPA là gì?
- **#225** (`Mid-level`) — Sự khác biệt giữa JPA và Hibernate là gì?
- **#226** (`Mid-level`) — Persistence context trong JPA là gì?
- **#227** (`Mid-level`) — Spring Data JPA mang lại điều gì so với JPA tiêu chuẩn?
- **#228** (`Mid-level`) — Thuộc tính spring.jpa.show-sql cấu hình điều gì?
- **#229** (`Mid-level`) — DataSource trong Spring Boot là gì?
- **#230** (`Mid-level`) — Spring Boot sử dụng connection pool nào theo mặc định?
- **#231** (`Mid-level`) — Thuộc tính spring.jpa.hibernate.ddl-auto dùng để làm gì?
- **#232** (`Mid-level`) — Giá trị ddl-auto nào nên được dùng trong môi trường production?
- **#233** (`Mid-level`) — Làm thế nào để cấu hình URL kết nối database?
- **#234** (`Mid-level`) — Khi Hibernate tạo schema trên một database nhúng, tại sao data.sql có thể thất bại khi khởi động?
- **#235** (`Mid-level`) — Rủi ro chính khi chạy các bài kiểm thử tích hợp trên H2 thay vì cơ sở dữ liệu production là gì?
- **#236** (`Mid-level`) — Thuộc tính nào cấu hình SQL dialect được Hibernate sử dụng?
- **#237** (`Mid-level`) — Spring Data JPA tạo truy vấn từ tên phương thức như thế nào?
- **#238** (`Mid-level`) — JpaRepository bổ sung những gì so với CrudRepository?
- **#239** (`Mid-level`) — Làm thế nào để cấu hình kích thước tối đa của connection pool cho HikariCP?
- **#240** (`Mid-level`) — Trong một ứng dụng Spring Boot 3 trở lên, annotation nào đánh dấu một lớp là entity JPA?
- **#241** (`Mid-level`) — Điều gì xảy ra nếu ddl-auto được cấu hình thành create trong môi trường production?
- **#242** (`Mid-level`) — Theo mặc định, Spring Boot làm gì với spring.jpa.open-in-view trong một ứng dụng web?
- **#243** (`Mid-level`) — Làm thế nào để buộc Hibernate định dạng SQL hiển thị trong log?
- **#244** (`Mid-level`) — Khi không có Flyway hay Liquibase, giá trị ddl-auto mặc định trên một database H2 nhúng là gì?
- **#245** (`Mid-level`) — Làm thế nào để bật console H2 trong ứng dụng Spring Boot?
- **#246** (`Mid-level`) — Tại sao nên ưu tiên các công cụ như Flyway thay vì ddl-auto trong production?

---

## Câu hỏi & Câu trả lời nhanh

### #222. JPA (Java Persistence API) là gì?
**Mức độ:** `Mid-level`

JPA là một đặc tả tiêu chuẩn của Java định nghĩa các giao diện chung cho việc lưu trữ đối tượng quan hệ. Nó cho phép ánh xạ các lớp Java sang các bảng cơ sở dữ liệu quan hệ. Hibernate, EclipseLink và OpenJPA là các triển khai của đặc tả này. Sử dụng JPA cho phép thay đổi triển khai ORM mà không cần viết lại mã nghiệp vụ.

### #223. Lợi thế chính của việc sử dụng JPA so với JDBC thuần là gì?
**Mức độ:** `Mid-level`

JPA cho phép thao tác với các đối tượng Java thay vì viết SQL thủ công. ORM tự động xử lý ánh xạ giữa các lớp và bảng, tạo các truy vấn SQL và quản lý các mối quan hệ giữa entity. Điều này giảm mã boilerplate, giảm lỗi ánh xạ thủ công và cải thiện khả năng bảo trì mã nghiệp vụ.

### #224. Vai trò chính của EntityManager trong JPA là gì?
**Mức độ:** `Mid-level`

EntityManager là giao diện trung tâm của JPA, quản lý vòng đời của entity và sự tương tác của nó với cơ sở dữ liệu. Nó cung cấp các phương thức để lưu, tìm kiếm, merge và xóa các entity, đồng thời theo dõi các instance đang được quản lý để các thay đổi của chúng được ghi xuống khi transaction được commit. Pool và việc tạo schema được cấu hình ở nơi khác.

### #225. Sự khác biệt giữa JPA và Hibernate là gì?
**Mức độ:** `Mid-level`

JPA là một đặc tả định nghĩa các giao diện và annotation tiêu chuẩn cho việc lưu trữ trong Java. Hibernate là một triển khai cụ thể của đặc tả này, được phát triển bởi Red Hat. Hibernate đã tồn tại trước JPA và ảnh hưởng lớn đến việc tạo ra đặc tả này. Hibernate cũng cung cấp các tính năng độc quyền vượt ra ngoài JPA.

### #226. Persistence context trong JPA là gì?
**Mức độ:** `Mid-level`

persistence context là một bộ nhớ đệm cấp một được quản lý bởi EntityManager, chứa tất cả các entity được tải hoặc tạo trong phiên hiện tại. Nó đảm bảo tính duy nhất của các instance entity và tự động phát hiện các thay đổi để tạo ra các truy vấn UPDATE phù hợp. persistence context cải thiện hiệu suất bằng cách tránh các truy vấn dư thừa tới cơ sở dữ liệu.

### #227. Spring Data JPA mang lại điều gì so với JPA tiêu chuẩn?
**Mức độ:** `Mid-level`

Spring Data JPA đơn giản hóa đáng kể việc sử dụng JPA bằng cách cung cấp các repository tự động tạo ra các triển khai CRUD. Chỉ cần tạo một giao diện kế thừa JpaRepository và Spring sẽ tạo ra mã triển khai. Spring Data JPA cũng cung cấp query methods được suy ra từ tên phương thức, phân trang tích hợp sẵn và quản lý transaction tự động.

### #228. Thuộc tính spring.jpa.show-sql cấu hình điều gì?
**Mức độ:** `Mid-level`

Thuộc tính spring.jpa.show-sql hiển thị các truy vấn SQL được tạo bởi Hibernate trong log của ứng dụng. Đây là một công cụ gỡ lỗi rất hữu ích để hiểu cách JPA chuyển đổi các thao tác trên entity thành truy vấn SQL. Trong môi trường phát triển, kết hợp thuộc tính này với spring.jpa.properties.hibernate.format_sql=true giúp cải thiện khả năng đọc của các truy vấn được hiển thị.

### #229. DataSource trong Spring Boot là gì?
**Mức độ:** `Mid-level`

DataSource là đối tượng cung cấp các kết nối JDBC tới database. Trong Spring Boot, DataSource được cấu hình tự động từ các thuộc tính spring.datasource.* như URL, username và password. Spring Boot mặc định sử dụng HikariCP làm connection pool để quản lý hiệu quả các kết nối có thể tái sử dụng tới database.

### #230. Spring Boot sử dụng connection pool nào theo mặc định?
**Mức độ:** `Mid-level`

Spring Boot sử dụng HikariCP làm connection pool mặc định kể từ phiên bản 2.0. HikariCP được công nhận là connection pool JDBC có hiệu năng cao nhất, với mức sử dụng bộ nhớ thấp và quản lý kết nối tối ưu. Nó được cấu hình tự động nếu các phụ thuộc HikariCP có trong classpath, điều này xảy ra với spring-boot-starter-data-jpa.

### #231. Thuộc tính spring.jpa.hibernate.ddl-auto dùng để làm gì?
**Mức độ:** `Mid-level`

Thuộc tính này cho công cụ schema của Hibernate biết phải làm gì với schema của database khi persistence unit khởi động. Các giá trị được chấp nhận là none, validate, update, create và create-drop. Nó không liên quan gì đến connection pool, cache hay mức cô lập, vốn được cấu hình qua các thuộc tính riêng.

### #232. Giá trị ddl-auto nào nên được dùng trong môi trường production?
**Mức độ:** `Mid-level`

Trong môi trường production, validate là giá trị được khuyến nghị vì nó kiểm tra xem schema của database có khớp với các entity hay không mà không sửa đổi nó. Điều này cho phép phát hiện các điểm không nhất quán khi khởi động mà không có nguy cơ mất dữ liệu hoặc làm hỏng schema hiện có. Việc di chuyển schema trong production nên được xử lý bởi các công cụ chuyên dụng như Flyway hoặc Liquibase.

### #233. Làm thế nào để cấu hình URL kết nối database?
**Mức độ:** `Mid-level`

URL kết nối được cấu hình thông qua thuộc tính spring.datasource.url trong tệp application.properties hoặc application.yml. URL này tuân theo định dạng JDBC chuẩn như jdbc:postgresql://localhost:5432/mydb hoặc jdbc:mysql://localhost:3306/mydb. Spring Boot tự động phát hiện driver JDBC phù hợp nếu phụ thuộc có trong classpath.

### #234. Khi Hibernate tạo schema trên một database nhúng, tại sao data.sql có thể thất bại khi khởi động?
**Mức độ:** `Mid-level`

Theo mặc định, việc khởi tạo DataSource dựa trên script chạy trước khi EntityManagerFactory của JPA được tạo, nên các câu lệnh INSERT trong data.sql nhắm vào những bảng mà Hibernate chưa tạo. Đặt spring.jpa.defer-datasource-initialization=true để các script chạy sau Hibernate. Trên một database nhúng, các script vẫn chạy mà không cần đặt spring.sql.init.mode.

### #235. Rủi ro chính khi chạy các bài kiểm thử tích hợp trên H2 thay vì cơ sở dữ liệu production là gì?
**Mức độ:** `Mid-level`

H2 khởi động nhanh và không cần URL, nhưng SQL dialect, kiểu dữ liệu và ràng buộc của nó khác với PostgreSQL hay MySQL. Một truy vấn hoặc migration có thể chạy được trên H2 nhưng vẫn thất bại trong production. Chạy kiểm thử trên engine thật với Testcontainers và @ServiceConnection sẽ thu hẹp khoảng cách đó.

### #236. Thuộc tính nào cấu hình SQL dialect được Hibernate sử dụng?
**Mức độ:** `Mid-level`

spring.jpa.database-platform, hoặc spring.jpa.properties.hibernate.dialect, chỉ định dialect của Hibernate, chẳng hạn PostgreSQLDialect, giúp điều chỉnh SQL được tạo ra cho phù hợp với cơ sở dữ liệu. JPA provider thường tự phát hiện dialect này. spring.sql.init.platform chỉ dùng để chọn các script khởi tạo SQL, còn spring.jooq.sql-dialect chỉ cấu hình jOOQ.

### #237. Spring Data JPA tạo truy vấn từ tên phương thức như thế nào?
**Mức độ:** `Mid-level`

Spring Data JPA phân tích tên phương thức của repository để tự động xây dựng truy vấn JPQL tương ứng. Ví dụ, findByEmailAndActiveTrue tạo ra một truy vấn lọc theo email và active. Tính năng này được gọi là query derivation, tuân theo các quy ước đặt tên nghiêm ngặt với các từ khóa như findBy, countBy, deleteBy, And, Or, OrderBy, v.v.

### #238. JpaRepository bổ sung những gì so với CrudRepository?
**Mức độ:** `Mid-level`

JpaRepository mở rộng ListCrudRepository và ListPagingAndSortingRepository, nên nó trả về List thay vì Iterable và hỗ trợ phân trang và sắp xếp. Nó cũng bổ sung các phương thức JPA như flush, saveAndFlush, deleteAllInBatch và getReferenceById. Các truy vấn suy ra từ tên phương thức và transaction mặc định đã hoạt động với một CrudRepository thông thường.

### #239. Làm thế nào để cấu hình kích thước tối đa của connection pool cho HikariCP?
**Mức độ:** `Mid-level`

spring.datasource.hikari.maximum-pool-size đặt giới hạn trên của pool HikariCP, với giá trị mặc định là 10. Mỗi pool có tiền tố riêng: tiền tố tomcat chỉ áp dụng cho pool Tomcat JDBC, minimum-idle là một thiết lập khác của HikariCP, và hibernate.connection.pool_size thuộc về Hibernate chứ không phải HikariCP.

### #240. Trong một ứng dụng Spring Boot 3 trở lên, annotation nào đánh dấu một lớp là entity JPA?
**Mức độ:** `Mid-level`

@Entity từ jakarta.persistence đánh dấu một lớp là entity JPA được ánh xạ tới một bảng, và lớp này cũng cần có @Id. Kể từ Spring Boot 3 và Hibernate 6, JPA nằm trong namespace jakarta, nên các import javax.persistence không còn được nhận diện. @Table chỉ tùy chỉnh việc ánh xạ bảng, còn @Persistent là một annotation đánh dấu chung của Spring Data.

### #241. Điều gì xảy ra nếu ddl-auto được cấu hình thành create trong môi trường production?
**Mức độ:** `Mid-level`

Với ddl-auto=create, Hibernate xóa toàn bộ các bảng hiện có và tạo lại chúng mỗi khi ứng dụng khởi động. Trong môi trường production, điều này sẽ gây mất dữ liệu hoàn toàn mỗi lần khởi động lại. Giá trị này chỉ dành cho môi trường phát triển cục bộ. Đối với production, validate hoặc none là những lựa chọn an toàn duy nhất, với các migration được quản lý bằng Flyway hoặc Liquibase.

### #242. Theo mặc định, Spring Boot làm gì với spring.jpa.open-in-view trong một ứng dụng web?
**Mức độ:** `Mid-level`

Trong một ứng dụng web, Spring Boot đăng ký OpenEntityManagerInViewInterceptor theo mặc định, nên một EntityManager luôn gắn với request và các association lazy vẫn có thể được tải trong controller hoặc view. Nó không mở transaction nào, nhưng khi đó các truy vấn cơ sở dữ liệu có thể chạy trong lúc render view. Đặt spring.jpa.open-in-view=false để tắt cơ chế này.

### #243. Làm thế nào để buộc Hibernate định dạng SQL hiển thị trong log?
**Mức độ:** `Mid-level`

Thuộc tính spring.jpa.properties.hibernate.format_sql=true bật tính năng định dạng SQL được tạo ra trong log. Khi kết hợp với spring.jpa.show-sql=true, nó giúp các truy vấn dễ đọc hơn nhiều với các dòng ngắt và thụt lề hợp lý. Để gỡ lỗi chi tiết hơn nữa, logging.level.org.hibernate.SQL=DEBUG và logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE cũng hiển thị các tham số được bind.

### #244. Khi không có Flyway hay Liquibase, giá trị ddl-auto mặc định trên một database H2 nhúng là gì?
**Mức độ:** `Mid-level`

Spring Boot chọn giá trị mặc định dựa trên loại database. Với một database nhúng H2, HSQL hoặc Derby mà không phát hiện công cụ quản lý schema nào, ddl-auto mặc định là create-drop, nên schema chỉ tồn tại cùng vòng đời của ứng dụng. Trong mọi trường hợp khác, giá trị mặc định là none, đó là lý do một database thật cần được cấu hình tường minh hoặc dùng công cụ migration.

### #245. Làm thế nào để bật console H2 trong ứng dụng Spring Boot?
**Mức độ:** `Mid-level`

Thuộc tính spring.h2.console.enabled=true bật console web H2 mà mặc định có thể truy cập tại /h2-console. Console này cho phép khám phá cơ sở dữ liệu H2 in-memory trong quá trình phát triển. Để tùy chỉnh đường dẫn, sử dụng spring.h2.console.path. Trong môi trường production, console này phải được vô hiệu hóa vì lý do bảo mật, nó chỉ hữu ích trong phát triển và kiểm thử.

### #246. Tại sao nên ưu tiên các công cụ như Flyway thay vì ddl-auto trong production?
**Mức độ:** `Mid-level`

Flyway và Liquibase áp dụng các script migration tường minh, có phiên bản, và ghi lại từng script trong một bảng lịch sử, nhờ đó mọi môi trường đều nhận cùng các thay đổi theo cùng một thứ tự và mỗi thay đổi đều có thể được review. ddl-auto suy ra các thay đổi từ entity khi khởi động, điều này có thể gây mất dữ liệu hoặc tạo ra những thay đổi ngoài ý muốn, và không để lại lịch sử nào.
