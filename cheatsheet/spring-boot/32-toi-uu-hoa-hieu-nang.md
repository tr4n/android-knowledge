# 32. Tối ưu hóa hiệu năng

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 30
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#719** (`Senior`) — Tại sao các đợt audit hiệu năng thường khuyến nghị đặt spring.jpa.open-in-view=false trong một ứng dụng web Spring Boot?
- **#720** (`Senior`) — Sau khi bật spring.threads.virtual.enabled=true, tại sao không nên tăng maximumPoolSize của HikariCP cho bằng số request đồng thời?
- **#721** (`Senior`) — Sự khác biệt giữa maximumPoolSize và minimumIdle trong HikariCP là gì?
- **#722** (`Senior`) — Công thức được HikariCP khuyến nghị để tính maximumPoolSize là gì?
- **#723** (`Senior`) — Một endpoint danh sách gọi một derived query của Spring Data JPA nhưng chỉ hiển thị ba trường của mỗi entity. Một closed projection dựa trên interface thay đổi điều gì?
- **#724** (`Senior`) — Tại sao connectionTimeout của HikariCP nên nhỏ hơn timeout của database?
- **#725** (`Senior`) — Vai trò của tham số idleTimeout trong HikariCP là gì?
- **#726** (`Senior`) — Sự khác biệt giữa connectionTimeout và validationTimeout trong HikariCP là gì?
- **#727** (`Senior`) — Lợi ích của tham số leakDetectionThreshold trong HikariCP là gì?
- **#728** (`Senior`) — @Transactional(readOnly = true) mang lại gì cho luồng đọc JPA với Hibernate trong một ứng dụng Spring?
- **#729** (`Senior`) — Trong một test service, orderRepository.findAll() chạy thêm các SELECTs cho customer dù không có gì đọc order.getCustomer(). Tại sao?
- **#730** (`Senior`) — Vấn đề N+1 trong JPA là gì?
- **#731** (`Senior`) — Làm thế nào để phát hiện vấn đề N+1 trong ứng dụng Spring Boot?
- **#732** (`Senior`) — Một method repository dùng JOIN FETCH trên một collection @OneToMany và nhận một Pageable. Hibernate làm gì?
- **#733** (`Senior`) — Sự khác biệt giữa JOIN FETCH và Entity Graph trong JPA là gì?
- **#734** (`Senior`) — Một endpoint infinite scroll trả về Page<Product>, và cơ sở dữ liệu cho thấy một truy vấn thừa tốn kém ở mỗi lần gọi. Cách khắc phục là gì?
- **#735** (`Senior`) — Lợi ích của batch processing trong JPA đối với các thao tác insert là gì?
- **#736** (`Senior`) — Làm thế nào để bật batch insert trong Hibernate với Spring Boot?
- **#737** (`Senior`) — Sự khác biệt về hiệu năng giữa JPQL và native SQL trong Spring Data JPA là gì?
- **#738** (`Senior`) — spring.jpa.show-sql=true ảnh hưởng đến hiệu năng trong môi trường production như thế nào?
- **#739** (`Senior`) — Sự khác biệt giữa cache cấp một (L1) và cache cấp hai (L2) trong Hibernate là gì?
- **#740** (`Senior`) — Với spring.jpa.hibernate.ddl-auto=none trong production, @Table(indexes = @Index(columnList = "email")) có tác dụng gì?
- **#741** (`Senior`) — Sự khác biệt giữa @Cacheable và @CachePut trong Spring là gì?
- **#742** (`Senior`) — Khi nào nên dùng annotation @CacheEvict trong Spring?
- **#743** (`Senior`) — Chiến lược cache nào được khuyến nghị cho dữ liệu được đọc thường xuyên nhưng ít khi bị thay đổi?
- **#744** (`Senior`) — Thiết lập JVM nào được khuyến nghị để định kích thước heap cho ứng dụng Spring Boot chạy trong container?
- **#745** (`Senior`) — Tham số -Xmx và -Xms tác động thế nào đến hiệu năng của ứng dụng Spring Boot?
- **#746** (`Senior`) — Thành phần Spring Boot nào cho phép giám sát các chỉ số hiệu năng của ứng dụng?
- **#747** (`Senior`) — Vai trò của Micrometer trong Spring Boot là gì?
- **#748** (`Senior`) — Làm thế nào để bật nén gzip cho các phản hồi HTTP trong Spring Boot nhằm cải thiện hiệu năng?

---

## Câu hỏi & Câu trả lời nhanh

### #719. Tại sao các đợt audit hiệu năng thường khuyến nghị đặt spring.jpa.open-in-view=false trong một ứng dụng web Spring Boot?
**Mức độ:** `Senior`

Spring Boot đăng ký OpenEntityManagerInViewInterceptor theo mặc định trong các ứng dụng web, nên persistence context vẫn mở cho đến khi request kết thúc và các liên kết lazy có thể được tải từ controller hoặc view, bên ngoài giao dịch của service. Những truy vấn muộn này rất dễ bị bỏ sót; tắt pattern này đi khiến việc tải dữ liệu trở thành một quyết định tường minh của tầng service có giao dịch.

### #720. Sau khi bật spring.threads.virtual.enabled=true, tại sao không nên tăng maximumPoolSize của HikariCP cho bằng số request đồng thời?
**Mức độ:** `Senior`

Virtual thread khiến thread trở nên rẻ nhưng không tăng thêm năng lực cho cơ sở dữ liệu: mỗi truy vấn vẫn cần một kết nối và tài nguyên phía server, nên một pool lớn hơn nhiều chủ yếu chỉ đẩy tranh chấp vào cơ sở dữ liệu. Một pool có giới hạn vốn đã đóng vai trò semaphore, cấu trúc mà Java khuyến nghị để giới hạn mức đồng thời với virtual thread, vì vậy hãy giữ pool có giới hạn và để bên gọi chờ một chút.

### #721. Sự khác biệt giữa maximumPoolSize và minimumIdle trong HikariCP là gì?
**Mức độ:** `Senior`

maximumPoolSize giới hạn tổng số kết nối, gồm cả đang hoạt động và rảnh rỗi, trong khi minimumIdle là số kết nối rảnh rỗi mà HikariCP cố gắng giữ sẵn sàng. Theo mặc định minimumIdle bằng maximumPoolSize, tạo ra một pool có kích thước cố định; HikariCP khuyến nghị giữ nguyên như vậy để pool có thể hấp thụ nhu cầu tăng đột ngột mà không phải mở kết nối mới.

### #722. Công thức được HikariCP khuyến nghị để tính maximumPoolSize là gì?
**Mức độ:** `Senior`

HikariCP khuyến nghị công thức: connections = ((core_count * 2) + effective_spindle_count) trong đó core_count đại diện cho số lượng lõi CPU và effective_spindle_count số lượng đĩa vật lý. Công thức thực nghiệm này xuất phát từ một nghiên cứu về PostgreSQL nhưng cũng áp dụng tốt cho các cơ sở dữ liệu hiện đại. Đối với hầu hết các ứng dụng đám mây (SSD), effective_spindle_count thường được coi là 1, cho ra giá trị thường nằm trong khoảng từ 10 đến 20 kết nối đối với các máy chủ điển hình.

### #723. Một endpoint danh sách gọi một derived query của Spring Data JPA nhưng chỉ hiển thị ba trường của mỗi entity. Một closed projection dựa trên interface thay đổi điều gì?
**Mức độ:** `Senior`

Với closed projection, tức một interface có mọi getter đều khớp với thuộc tính của entity, Spring Data biết mọi thuộc tính cần dùng và có thể tối ưu truy vấn, chỉ chọn các cột đó qua một tuple query thay vì tải toàn bộ entity. Open projection dùng biểu thức @Value sẽ mất tối ưu này, vì biểu thức có thể đọc bất kỳ thuộc tính nào của entity.

### #724. Tại sao connectionTimeout của HikariCP nên nhỏ hơn timeout của database?
**Mức độ:** `Senior`

connectionTimeout của HikariCP phải nhỏ hơn timeout của database để cho phép ứng dụng phát hiện các vấn đề về pool (cạn kiệt kết nối) trước khi database đóng kết nối. Nếu connectionTimeout lớn hơn, database có thể đóng kết nối trong khi HikariCP đang chờ, gây ra các exception không thể đoán trước. Cấu hình này cho phép hành vi fail-fast có thể dự đoán được và tạo điều kiện chẩn đoán các vấn đề về kích thước pool.

### #725. Vai trò của tham số idleTimeout trong HikariCP là gì?
**Mức độ:** `Senior`

Tham số idleTimeout (mặc định 600000 ms hoặc 10 phút) xác định thời gian tối đa một kết nối có thể ở trạng thái idle trong pool trước khi bị HikariCP đóng. Điều này cho phép giải phóng các tài nguyên kết nối không sử dụng trong khi vẫn duy trì minimumIdle kết nối hoạt động. Cơ chế này ngăn việc tích lũy các kết nối idle tiêu tốn tài nguyên (bộ nhớ database, slot kết nối) mà không được sử dụng. Giá trị 0 sẽ vô hiệu hóa hành vi này.

### #726. Sự khác biệt giữa connectionTimeout và validationTimeout trong HikariCP là gì?
**Mức độ:** `Senior`

connectionTimeout (mặc định 30000 ms) là thời gian chờ tối đa để lấy một kết nối từ pool, trong khi validationTimeout (mặc định 5000 ms) là thời gian tối đa được cấp phát để xác thực rằng một kết nối vẫn còn hoạt động thông qua một truy vấn kiểm tra (SELECT 1). validationTimeout phải nhỏ hơn connectionTimeout. Nếu việc xác thực thất bại hoặc vượt quá validationTimeout, HikariCP coi kết nối đã chết và tạo một kết nối mới.

### #727. Lợi ích của tham số leakDetectionThreshold trong HikariCP là gì?
**Mức độ:** `Senior`

leakDetectionThreshold bị vô hiệu hóa theo mặc định (0). Khi được thiết lập, HikariCP ghi log cảnh báo về khả năng rò rỉ nếu một kết nối nằm ngoài pool lâu hơn ngưỡng này. Nó chỉ báo cáo: HikariCP không tự đóng kết nối, nên nguyên nhân, thường là thiếu lệnh close hoặc một giao dịch kéo dài quá mức, phải được sửa trong mã.

### #728. @Transactional(readOnly = true) mang lại gì cho luồng đọc JPA với Hibernate trong một ứng dụng Spring?
**Mức độ:** `Senior`

Với Hibernate, Spring đặt flush mode thành MANUAL trong giao dịch read-only, nên Hibernate bỏ qua dirty check, một lợi ích đáng kể với các cây đối tượng lớn, và cờ này cũng được truyền cho JDBC driver dưới dạng hint. Bản thân nó không định tuyến truy vấn sang read replica; việc đó cần một cấu hình routing riêng.

### #729. Trong một test service, orderRepository.findAll() chạy thêm các SELECTs cho customer dù không có gì đọc order.getCustomer(). Tại sao?
**Mức độ:** `Senior`

JPA đặt các liên kết @ManyToOne là EAGER theo mặc định, nên Hibernate phải tải customer của mỗi order ngay khi các order được tải, dù mã có đọc nó hay không. Chính tài liệu hướng dẫn của Hibernate gọi giá trị mặc định này là một tính năng sai lầm: hãy khai báo fetch = FetchType.LAZY và tải liên kết một cách tường minh, bằng join fetch hoặc entity graph, chỉ ở nơi cần.

### #730. Vấn đề N+1 trong JPA là gì?
**Mức độ:** `Senior`

Vấn đề N+1 xảy ra khi JPA thực thi 1 truy vấn để tải N entity cha, sau đó thực hiện thêm N truy vấn để tải các liên kết của mỗi entity (tổng cộng: N+1 truy vấn). Ví dụ, tải 100 Order cùng với Customer liên kết có thể tạo ra 1 truy vấn cho Order + 100 truy vấn cho từng Customer. Vấn đề này phổ biến với FetchType.LAZY và làm giảm hiệu năng nghiêm trọng. Giải pháp là sử dụng JOIN FETCH, Entity Graph hoặc projection DTO để tải mọi thứ trong một truy vấn duy nhất.

### #731. Làm thế nào để phát hiện vấn đề N+1 trong ứng dụng Spring Boot?
**Mức độ:** `Senior`

Vấn đề N+1 chủ yếu được phát hiện bằng cách bật log SQL thông qua spring.jpa.show-sql=true hoặc logging.level.org.hibernate.SQL=DEBUG trong application.yml. Khi quan sát log, ta sẽ thấy nhiều truy vấn SELECT lặp lại được thực thi tuần tự để tải các liên kết. Các công cụ như Hibernate Statistics (spring.jpa.properties.hibernate.generate_statistics=true) hoặc các APM như New Relic, Datadog cũng cho phép trực quan hóa số lượng truy vấn theo từng endpoint. Sự xuất hiện của hàng chục/hàng trăm câu SELECT tương tự cho thấy có vấn đề N+1.

### #732. Một method repository dùng JOIN FETCH trên một collection @OneToMany và nhận một Pageable. Hibernate làm gì?
**Mức độ:** `Senior`

Một SQL limit trên phép join sẽ cắt ngang một collection, nên Hibernate đọc mọi dòng khớp và áp dụng giới hạn trang trong bộ nhớ, điều này cho hiệu năng kém trên các bảng lớn. Hãy phân trang trên IDs của entity cha trước rồi tải các collection trong một truy vấn thứ hai, hoặc đặt hibernate.query.fail_on_pagination_over_collection_fetch để ném ra exception thay vào đó.

### #733. Sự khác biệt giữa JOIN FETCH và Entity Graph trong JPA là gì?
**Mức độ:** `Senior`

JOIN FETCH là một mệnh đề JPQL rõ ràng trong các truy vấn (@Query) để tải các liên kết thông qua join, trong khi Entity Graph (@EntityGraph, @NamedEntityGraph) là một cách tiếp cận khai báo được định nghĩa trên entity hoặc repository để chỉ định những liên kết nào cần tải. Entity Graph linh hoạt hơn (có thể tái sử dụng, tránh truy vấn tùy chỉnh), nhưng JOIN FETCH cung cấp khả năng kiểm soát chi tiết hơn (DISTINCT, WHERE, ORDER BY). Entity Graph cũng hỗ trợ attributePaths để định nghĩa động các liên kết cần tải mà không cần sửa đổi các entity.

### #734. Một endpoint infinite scroll trả về Page<Product>, và cơ sở dữ liệu cho thấy một truy vấn thừa tốn kém ở mỗi lần gọi. Cách khắc phục là gì?
**Mức độ:** `Senior`

Một Page cần tổng số phần tử, nên Spring Data chạy thêm một truy vấn count, có thể tốn kém trên các bảng lớn. Một Slice chỉ biết liệu có slice tiếp theo hay không: nó đọc kích thước trang cộng thêm một dòng và bỏ qua count, đó là tất cả những gì infinite scroll cần.

### #735. Lợi ích của batch processing trong JPA đối với các thao tác insert là gì?
**Mức độ:** `Senior`

JDBC batching gửi nhiều câu lệnh INSERT, UPDATE hoặc DELETE tới cơ sở dữ liệu trong một lần truyền qua lại mạng thay vì mỗi câu lệnh một lần. Hibernate không bật batching theo mặc định, nên một vòng lặp lưu nhiều entity phải chịu độ trễ mạng cho từng dòng. Lợi ích phụ thuộc vào độ trễ và khối lượng dữ liệu, vì vậy hãy đo lường trên workload thực tế.

### #736. Làm thế nào để bật batch insert trong Hibernate với Spring Boot?
**Mức độ:** `Senior`

Để bật batch insert trong Hibernate, cần cấu hình hai property trong application.yml: spring.jpa.properties.hibernate.jdbc.batch_size (ví dụ 20 để gom thành các batch 20) và spring.jpa.properties.hibernate.order_inserts=true (để sắp xếp các lần chèn theo loại entity). Đối với các entity dùng GenerationType.IDENTITY, batching bị tắt vì cơ sở dữ liệu phải trả về ID sau mỗi lần chèn. Dùng GenerationType.SEQUENCE hoặc GenerationType.TABLE sẽ bật được batching. Hãy bật logging để xác minh rằng batching hoạt động hiệu quả.

### #737. Sự khác biệt về hiệu năng giữa JPQL và native SQL trong Spring Data JPA là gì?
**Mức độ:** `Senior`

Hibernate cache các query plan theo mặc định, nên việc dịch một truy vấn JPQL không bị lặp lại ở mỗi lần gọi, và dù thế nào cơ sở dữ liệu cũng thực thi SQL thuần. Các truy vấn native đáng dùng khi cần những gì JPQL không diễn đạt được, như cú pháp đặc thù của từng nhà cung cấp hoặc optimizer hint, với cái giá là mất tính di động.

### #738. spring.jpa.show-sql=true ảnh hưởng đến hiệu năng trong môi trường production như thế nào?
**Mức độ:** `Senior`

show-sql khiến Hibernate ghi từng câu lệnh thẳng ra standard output, nằm ngoài logging framework, nên không thể lọc theo level, chuyển hướng tới file appender hay chạy bất đồng bộ. Khi có tải, điều này thêm các thao tác ghi console đồng bộ ở mỗi truy vấn. Nên dùng logging.level.org.hibernate.SQL=DEBUG, và chỉ bật khi đang chẩn đoán.

### #739. Sự khác biệt giữa cache cấp một (L1) và cache cấp hai (L2) trong Hibernate là gì?
**Mức độ:** `Senior`

Cache L1 (first-level cache) là tự động, được bật theo mặc định và có phạm vi giới hạn trong session Hibernate (EntityManager). Nó lưu trữ các entity được tải trong một transaction và bị xóa khi transaction kết thúc. Cache L2 (second-level cache) là tùy chọn, bị tắt theo mặc định và được chia sẻ giữa tất cả các session Hibernate trong ứng dụng. Nó tồn tại vượt ra ngoài phạm vi của transaction và cần một implementation bên ngoài (EhCache, Redis, Caffeine). L1 cải thiện hiệu năng trong một transaction, L2 cải thiện hiệu năng giữa các transaction đối với dữ liệu được đọc thường xuyên.

### #740. Với spring.jpa.hibernate.ddl-auto=none trong production, @Table(indexes = @Index(columnList = "email")) có tác dụng gì?
**Mức độ:** `Senior`

Jakarta Persistence chỉ dùng @Index trong quá trình sinh schema. Khi ddl-auto được đặt là none hoặc validate, không có DDL nào chạy, nên index chỉ tồn tại nếu một migration Flyway hoặc Liquibase tạo ra nó. Hãy kiểm tra execution plan bằng EXPLAIN của cơ sở dữ liệu để xác nhận rằng một truy vấn chậm thực sự dùng index đó.

### #741. Sự khác biệt giữa @Cacheable và @CachePut trong Spring là gì?
**Mức độ:** `Senior`

@Cacheable kiểm tra xem giá trị có tồn tại trong cache hay không trước khi thực thi method (mẫu cache-aside), trong khi @CachePut luôn thực thi method và cập nhật cache bằng kết quả (mẫu write-through). @Cacheable tránh việc thực thi nếu giá trị đã có trong cache, còn @CachePut đảm bảo cache được đồng bộ sau mỗi lần gọi. Dùng @Cacheable cho các thao tác đọc (GET), dùng @CachePut cho các thao tác cập nhật (PUT) cần làm mới cache. Không bao giờ kết hợp cả hai trên cùng một method.

### #742. Khi nào nên dùng annotation @CacheEvict trong Spring?
**Mức độ:** `Senior`

@CacheEvict cho phép vô hiệu hóa (xóa) các mục trong cache khi dữ liệu nền tảng bị thay đổi hoặc bị xóa. Ví dụ, @CacheEvict(value="products", key="#id") trên deleteProduct(Long id) sẽ xóa sản phẩm khỏi cache sau khi nó bị xóa trong cơ sở dữ liệu. Dùng allEntries=true để xóa toàn bộ cache của một tên nhất định. @CacheEvict đảm bảo tính nhất quán giữa cache và cơ sở dữ liệu bằng cách tránh phục vụ dữ liệu cũ (stale data). Điều này rất quan trọng đối với các thao tác DELETE và UPDATE then chốt.

### #743. Chiến lược cache nào được khuyến nghị cho dữ liệu được đọc thường xuyên nhưng ít khi bị thay đổi?
**Mức độ:** `Senior`

Với dữ liệu tham chiếu được đọc thường xuyên và ít khi bị thay đổi, cache-aside là phù hợp: @Cacheable nạp cache theo nhu cầu, @CacheEvict xóa các entry khi dữ liệu thay đổi, và một TTL dài như spring.cache.caffeine.spec=expireAfterWrite=12h đóng vai trò lưới an toàn nếu một lần eviction bị bỏ sót. Các entry hiếm khi cần tải lại, nên hit ratio luôn cao.

### #744. Thiết lập JVM nào được khuyến nghị để định kích thước heap cho ứng dụng Spring Boot chạy trong container?
**Mức độ:** `Senior`

Trên Linux, UseContainerSupport được bật mặc định, nên JVM đã đọc được giới hạn của container và không cần flag nào. Heap tối đa mặc định chỉ bằng 25 phần trăm bộ nhớ đó, thường gây lãng phí; MaxRAMPercentage đặt tỷ lệ này một cách tường minh và vẫn đúng khi giới hạn thay đổi. Hãy chừa khoảng trống cho metaspace, thread stack và direct buffer.

### #745. Tham số -Xmx và -Xms tác động thế nào đến hiệu năng của ứng dụng Spring Boot?
**Mức độ:** `Senior`

-Xmx đặt heap tối đa và -Xms đặt heap ban đầu. Đặt chúng bằng nhau giúp tránh các chu kỳ mở rộng và thu hẹp heap lúc runtime, đồng thời làm cho việc sử dụng bộ nhớ trong container trở nên dễ dự đoán. Heap quá nhỏ gây ra GC thường xuyên và OutOfMemoryError, trong khi heap quá lớn để lại quá ít chỗ cho metaspace, thread stack và bộ nhớ native.

### #746. Thành phần Spring Boot nào cho phép giám sát các chỉ số hiệu năng của ứng dụng?
**Mức độ:** `Senior`

Spring Boot Actuator, được xây dựng trên Micrometer, phơi bày các chỉ số JVM, HTTP server, HikariCP và cache qua /actuator/metrics, và qua /actuator/prometheus khi micrometer-registry-prometheus có trong classpath. Theo mặc định chỉ health được phơi bày qua HTTP, vì vậy hãy liệt kê các endpoint trong management.endpoints.web.exposure.include.

### #747. Vai trò của Micrometer trong Spring Boot là gì?
**Mức độ:** `Senior`

Micrometer là một facade đo lường trung lập với nhà cung cấp, giống như SLF4J đối với log: mã ghi nhận các giá trị Counter, Gauge hoặc Timer qua một API duy nhất, và các registry xuất chúng sang Prometheus, Datadog và các hệ thống khác. Actuator được xây dựng trên nó, và Observation API của nó cũng cung cấp dữ liệu cho tracing thông qua Micrometer Tracing.

### #748. Làm thế nào để bật nén gzip cho các phản hồi HTTP trong Spring Boot nhằm cải thiện hiệu năng?
**Mức độ:** `Senior`

Nén phản hồi bị tắt theo mặc định trong Spring Boot. Đặt server.compression.enabled=true khiến server nhúng nén các phản hồi có content type nằm trong server.compression.mime-types, mặc định gồm các kiểu văn bản và JSON phổ biến, và có độ dài đạt server.compression.min-response-size, mặc định là 2KB. Đây là sự đánh đổi CPU lấy băng thông.
