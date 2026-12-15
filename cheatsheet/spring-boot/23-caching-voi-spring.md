# 23. Caching với Spring

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#506** (`Mid-level`) — Vai trò chính của annotation @Cacheable trong Spring là gì?
- **#507** (`Mid-level`) — Annotation nào là cần thiết để bật hỗ trợ caching trong một ứng dụng Spring Boot?
- **#508** (`Mid-level`) — Sự khác biệt chính giữa @Cacheable và @CachePut là gì?
- **#509** (`Mid-level`) — Vai trò của annotation @CacheEvict trong Spring là gì?
- **#510** (`Mid-level`) — Spring Boot cấu hình CacheManager nào khi không có thư viện cache provider nào trên classpath?
- **#511** (`Mid-level`) — Làm thế nào để chỉ định tên cache trong annotation @Cacheable?
- **#512** (`Mid-level`) — Annotation nào cho phép kết hợp nhiều thao tác cache trên cùng một phương thức?
- **#513** (`Mid-level`) — Cần triển khai những interface nào để tích hợp một back end lưu trữ mới vào lớp trừu tượng cache của Spring?
- **#514** (`Mid-level`) — Spring tạo khóa cache mặc định như thế nào cho một phương thức được annotation với @Cacheable?
- **#515** (`Mid-level`) — Làm thế nào để tùy chỉnh khóa cache bằng biểu thức SpEL trong @Cacheable?
- **#516** (`Mid-level`) — Thuộc tính nào của @Cacheable có thể bỏ qua việc cache dựa trên giá trị trả về của phương thức?
- **#517** (`Mid-level`) — Tác dụng của thuộc tính allEntries=true trong @CacheEvict là gì?
- **#518** (`Mid-level`) — Lợi ích của thuộc tính beforeInvocation=true trong @CacheEvict là gì?
- **#519** (`Mid-level`) — Phụ thuộc Spring Boot Starter nào cho phép tích hợp Redis làm cache một cách dễ dàng?
- **#520** (`Mid-level`) — Làm thế nào để mỗi Redis cache có TTL riêng trong Spring Boot?
- **#521** (`Mid-level`) — Ưu điểm chính của Caffeine so với ConcurrentMapCacheManager là gì?
- **#522** (`Mid-level`) — Thuộc tính nào của @Cacheable bật chế độ đồng bộ để tránh các vấn đề cache stampede?
- **#523** (`Mid-level`) — Tại sao các annotation cache không hoạt động trên các lệnh gọi phương thức nội bộ (self-invocation)?
- **#524** (`Mid-level`) — Làm thế nào để triển khai một KeyGenerator tùy chỉnh nhằm tạo các khóa cache phức tạp?
- **#525** (`Mid-level`) — Một phương thức @Transactional cập nhật cache. Làm thế nào để thay đổi trên cache chỉ xảy ra sau khi commit thành công?
- **#526** (`Mid-level`) — Làm thế nào để bật thống kê cache để giám sát hiệu năng trong Spring Boot?
- **#527** (`Mid-level`) — Nhược điểm chính của ConcurrentMapCacheManager trong môi trường phân tán là gì?
- **#528** (`Mid-level`) — Làm thế nào để cấu hình Redis sử dụng serialization JSON thay vì serialization Java mặc định?
- **#529** (`Mid-level`) — Caffeine sử dụng chiến lược eviction nào theo mặc định để quản lý kích thước cache?
- **#530** (`Mid-level`) — Làm thế nào để xử lý hiệu quả cache warming (làm nóng trước) khi khởi động ứng dụng?

---

## Câu hỏi & Câu trả lời nhanh

### #506. Vai trò chính của annotation @Cacheable trong Spring là gì?
**Mức độ:** `Mid-level`

@Cacheable lưu kết quả của một method vào cache để tránh thực thi lặp lại với cùng các tham số. Điều này cải thiện đáng kể hiệu năng cho các thao tác tốn kém như truy vấn cơ sở dữ liệu hoặc gọi API bên ngoài. Sử dụng @Cacheable cho các method đọc được gọi thường xuyên với cùng đối số để giảm tải lên tài nguyên.

### #507. Annotation nào là cần thiết để bật hỗ trợ caching trong một ứng dụng Spring Boot?
**Mức độ:** `Mid-level`

@EnableCaching đăng ký hạ tầng proxy chặn các lời gọi @Cacheable, @CachePut và @CacheEvict, và Spring Boot chỉ tự động cấu hình một CacheManager khi annotation này có mặt. Nếu không có nó, các annotation cache sẽ bị bỏ qua một cách âm thầm. Hãy đặt nó trên một class @Configuration riêng thay vì class chính để các test có thể chạy mà không có caching.

### #508. Sự khác biệt chính giữa @Cacheable và @CachePut là gì?
**Mức độ:** `Mid-level`

@Cacheable bỏ qua việc thực thi method nếu kết quả đã có trong cache, trong khi @CachePut luôn thực thi method và cập nhật cache với kết quả mới. Dùng @Cacheable cho thao tác đọc (tránh tính toán lặp lại) và @CachePut cho các thao tác cập nhật cần làm mới cache mà không bỏ qua việc thực thi method.

### #509. Vai trò của annotation @CacheEvict trong Spring là gì?
**Mức độ:** `Mid-level`

@CacheEvict xóa các entry khỏi một hoặc nhiều cache, thường được dùng trên các method cập nhật hoặc xóa, để các lần đọc sau không trả về dữ liệu cũ. Khác với @Cacheable, method luôn được thực thi, và entry tương ứng bị loại bỏ để lần đọc tiếp theo tải lại dữ liệu mới từ nguồn.

### #510. Spring Boot cấu hình CacheManager nào khi không có thư viện cache provider nào trên classpath?
**Mức độ:** `Mid-level`

Khi không có bean CacheManager nào được định nghĩa và không tìm thấy provider được hỗ trợ nào như JCache, Hazelcast, Redis hay Caffeine trên classpath, Spring Boot dùng provider simple: một ConcurrentMapCacheManager dựa trên ConcurrentHashMap. Nó không có thời gian hết hạn hay giới hạn kích thước, nên phù hợp cho phát triển và test hơn là production.

### #511. Làm thế nào để chỉ định tên cache trong annotation @Cacheable?
**Mức độ:** `Mid-level`

Tên cache được chỉ định thông qua thuộc tính value hoặc cacheNames của @Cacheable, ví dụ @Cacheable("users") hoặc @Cacheable(cacheNames="users"). Tên cache cho phép nhóm các mục cache một cách logic và quản lý chúng riêng biệt (thời gian hết hạn khác nhau, eviction có mục tiêu). Nhiều phương thức có thể chia sẻ cùng một tên cache để chia sẻ dữ liệu được cache.

### #512. Annotation nào cho phép kết hợp nhiều thao tác cache trên cùng một phương thức?
**Mức độ:** `Mid-level`

@Caching là một container chứa nhiều annotation @Cacheable, @CachePut hoặc @CacheEvict. Nó cần thiết khi cùng một loại annotation phải xuất hiện nhiều lần, chẳng hạn hai @CacheEvict trên các cache khác nhau. @CacheConfig chỉ chia sẻ cấu hình ở cấp class, nhiều cacheNames vẫn chỉ tạo thành một thao tác, và @CacheResult là một annotation của JCache.

### #513. Cần triển khai những interface nào để tích hợp một back end lưu trữ mới vào lớp trừu tượng cache của Spring?
**Mức độ:** `Mid-level`

Với một kho lưu trữ không hỗ trợ JSR-107, Spring cần một CacheManager, trả về một Cache theo tên, và một Cache, đọc, ghi và xóa các entry. Các tích hợp Caffeine và Redis cung cấp sẵn cả hai, thường dưới dạng các adapter mỏng. CacheResolver, KeyGenerator, CachingConfigurer và CacheErrorHandler là các điểm tùy chỉnh tùy chọn, không phải phần lưu trữ.

### #514. Spring tạo khóa cache mặc định như thế nào cho một phương thức được annotation với @Cacheable?
**Mức độ:** `Mid-level`

Spring mặc định sử dụng các tham số của phương thức để tạo khóa cache thông qua SimpleKeyGenerator. Nếu phương thức có một tham số duy nhất, tham số đó trở thành khóa. Với nhiều tham số, Spring tạo một SimpleKey tổng hợp từ tất cả các tham số đó. Đối với phương thức không có tham số, Spring sử dụng SimpleKey.EMPTY.

### #515. Làm thế nào để tùy chỉnh khóa cache bằng biểu thức SpEL trong @Cacheable?
**Mức độ:** `Mid-level`

Thuộc tính key của @Cacheable chấp nhận các biểu thức SpEL để tạo khóa tùy chỉnh. Ví dụ, @Cacheable(value="users", key="#id") sử dụng tham số id làm khóa, trong khi @Cacheable(key="#user.email") sử dụng thuộc tính email của đối tượng user. SpEL cho phép tạo các khóa phức tạp bằng cách kết hợp nhiều trường hoặc áp dụng các phép biến đổi.

### #516. Thuộc tính nào của @Cacheable có thể bỏ qua việc cache dựa trên giá trị trả về của phương thức?
**Mức độ:** `Mid-level`

unless được đánh giá sau khi phương thức trả về, nên nó có thể kiểm tra #result, ví dụ unless = "#result == null", và chặn việc cache giá trị đó. Trên @Cacheable, condition được đánh giá trước lời gọi và không thấy được kết quả, key chỉ tính toán khóa cache, còn cacheResolver chỉ chọn những cache nào được sử dụng.

### #517. Tác dụng của thuộc tính allEntries=true trong @CacheEvict là gì?
**Mức độ:** `Mid-level`

@CacheEvict với allEntries=true xóa hoàn toàn cache được chỉ định, loại bỏ tất cả các mục. Điều này hữu ích sau các thao tác ảnh hưởng đến nhiều mục, như cập nhật hàng loạt hoặc nhập dữ liệu. Nếu không có allEntries=true, chỉ mục khớp với khóa được tạo từ các tham số phương thức bị loại bỏ. Hãy sử dụng allEntries=true một cách thận trọng vì nó có thể làm giảm hiệu suất nếu cache phải được xây dựng lại thường xuyên.

### #518. Lợi ích của thuộc tính beforeInvocation=true trong @CacheEvict là gì?
**Mức độ:** `Mid-level`

Thuộc tính beforeInvocation=true trong @CacheEvict đảm bảo cache được xóa trước khi thực thi phương thức, ngay cả khi phương thức ném ra một exception. Theo mặc định (beforeInvocation=false), cache chỉ được xóa sau khi thực thi thành công. Điều này hữu ích cho các thao tác xóa khi cache phải được vô hiệu hóa ngay cả khi thất bại một phần, tránh sự không nhất quán giữa cache và cơ sở dữ liệu.

### #519. Phụ thuộc Spring Boot Starter nào cho phép tích hợp Redis làm cache một cách dễ dàng?
**Mức độ:** `Mid-level`

spring-boot-starter-data-redis mang đến Redis client và cấu hình tự động cho kết nối của nó. Khi caching đã được bật bằng @EnableCaching và Redis khả dụng và đã được cấu hình, Spring Boot tự động cấu hình một RedisCacheManager, trừ khi ứng dụng định nghĩa CacheManager riêng. spring-boot-starter-cache bổ sung các phụ thuộc caching cơ bản.

### #520. Làm thế nào để mỗi Redis cache có TTL riêng trong Spring Boot?
**Mức độ:** `Mid-level`

spring.cache.redis.time-to-live đặt một TTL chung cho mọi Redis cache. Để có giá trị riêng cho từng cache, hãy đăng ký một RedisCacheManagerBuilderCustomizer và gọi withCacheConfiguration với một RedisCacheConfiguration có entryTtl khác. spring.data.redis.timeout là timeout của client, còn @CacheConfig chỉ chia sẻ các thiết lập cache như tên.

### #521. Ưu điểm chính của Caffeine so với ConcurrentMapCacheManager là gì?
**Mức độ:** `Mid-level`

ConcurrentMapCacheManager lưu các entry trong một ConcurrentHashMap thông thường, tăng trưởng không giới hạn. Caffeine bổ sung eviction theo kích thước, hết hạn sau khi ghi hoặc truy cập, và thống kê hit và miss tùy chọn, khiến nó trở thành lựa chọn thông dụng cho một cache cục bộ có giới hạn. Nó chỉ cục bộ trong một JVM, nên không hỗ trợ clustering cũng như không lưu trữ xuống đĩa.

### #522. Thuộc tính nào của @Cacheable bật chế độ đồng bộ để tránh các vấn đề cache stampede?
**Mức độ:** `Mid-level`

Với sync=true, chỉ một luồng tính toán giá trị cho một khóa không có trong cache, trong khi các lời gọi khác cho khóa đó chờ rồi đọc kết quả đã được cache, giúp ngăn cache stampede. condition và unless chỉ quyết định có cache hay không, beforeInvocation thuộc về @CacheEvict, và sync không thể kết hợp với unless.

### #523. Tại sao các annotation cache không hoạt động trên các lệnh gọi phương thức nội bộ (self-invocation)?
**Mức độ:** `Mid-level`

Các annotation cache của Spring hoạt động thông qua các proxy AOP chặn các lệnh gọi phương thức. Các lệnh gọi nội bộ (một phương thức gọi một phương thức khác trong cùng lớp) bỏ qua proxy và các annotation bị bỏ qua. Để giải quyết, hãy chuyển phương thức được gắn annotation sang một bean khác hoặc inject self qua ApplicationContext và gọi thông qua proxy. Đây là một hạn chế cơ bản của AOP dựa trên proxy.

### #524. Làm thế nào để triển khai một KeyGenerator tùy chỉnh nhằm tạo các khóa cache phức tạp?
**Mức độ:** `Mid-level`

Tạo một lớp triển khai interface KeyGenerator với phương thức generate(Object target, Method method, Object... params) trả về khóa tùy chỉnh. Đăng ký bean này trong ngữ cảnh Spring và tham chiếu nó qua thuộc tính keyGenerator của @Cacheable. Cách này cho phép tạo các khóa phức tạp bằng cách kết hợp nhiều tham số, áp dụng các phép biến đổi hoặc đưa vào dữ liệu ngữ cảnh. Hãy ưu tiên SpEL cho các trường hợp đơn giản và KeyGenerator cho logic phức tạp.

### #525. Một phương thức @Transactional cập nhật cache. Làm thế nào để thay đổi trên cache chỉ xảy ra sau khi commit thành công?
**Mức độ:** `Mid-level`

Mặc định, lớp trừu tượng cache bỏ qua transaction, nên một thao tác put hoặc eviction có thể xảy ra ngay cả khi transaction sau đó bị rollback. TransactionAwareCacheManagerProxy bọc từng Cache để put, evict và clear chỉ chạy sau khi commit thành công. RedisCacheManager cung cấp điều tương tự thông qua transactionAware() trên builder của nó.

### #526. Làm thế nào để bật thống kê cache để giám sát hiệu năng trong Spring Boot?
**Mức độ:** `Mid-level`

Thống kê cache bị tắt theo mặc định. Đối với Caffeine, thêm recordStats vào spring.cache.caffeine.spec hoặc gọi recordStats() trên builder Caffeine. Đối với Redis, gọi enableStatistics() trên builder của RedisCacheManager. Sau đó Actuator công bố các chỉ số Micrometer như cache.gets, cache.puts và cache.evictions.

### #527. Nhược điểm chính của ConcurrentMapCacheManager trong môi trường phân tán là gì?
**Mức độ:** `Mid-level`

ConcurrentMapCacheManager là một cache cục bộ trong bộ nhớ không được chia sẻ giữa nhiều instance ứng dụng. Trong môi trường phân tán có load balancing, mỗi instance duy trì cache riêng của nó, gây ra sự không nhất quán và giảm tỷ lệ hit của cache. Đối với môi trường sản xuất phân tán, hãy sử dụng một cache tập trung như Redis hoặc Hazelcast được chia sẻ giữa tất cả các instance ứng dụng.

### #528. Làm thế nào để cấu hình Redis sử dụng serialization JSON thay vì serialization Java mặc định?
**Mức độ:** `Mid-level`

Định nghĩa một bean RedisCacheConfiguration có serializeValuesWith sử dụng GenericJacksonJsonRedisSerializer, serializer Jackson 3 được bổ sung trong Spring Data Redis 4.0; GenericJackson2JsonRedisSerializer đã bị deprecated và sẽ bị loại bỏ. Khi đó các giá trị được cache sẽ được lưu dưới dạng JSON dễ đọc thay vì serialization JDK, serializer giá trị mặc định của Redis cache.

### #529. Caffeine sử dụng chiến lược eviction nào theo mặc định để quản lý kích thước cache?
**Mức độ:** `Mid-level`

Caffeine sử dụng chiến lược eviction Window TinyLFU (W-TinyLFU), một biến thể tối ưu của LFU (Least Frequently Used) kết hợp với LRU (Least Recently Used). Chiến lược này kết hợp tần suất truy cập và độ gần đây để xác định các mục cần loại bỏ, mang lại hiệu năng tốt hơn so với chỉ LRU. W-TinyLFU bảo vệ chống lại việc quét cache và các truy cập rời rạc trong khi giữ lại các mục được sử dụng thường xuyên. Cấu hình kích thước tối đa bằng maximumSize() để bật eviction tự động.

### #530. Làm thế nào để xử lý hiệu quả cache warming (làm nóng trước) khi khởi động ứng dụng?
**Mức độ:** `Mid-level`

Triển khai một CommandLineRunner hoặc ApplicationListener tải dữ liệu quan trọng vào cache khi khởi động thông qua các lệnh gọi đến các phương thức được chú thích @Cacheable hoặc bằng cách sử dụng trực tiếp CacheManager để điền vào cache. Điều này tránh được cold start và cải thiện hiệu năng của yêu cầu đầu tiên. Ưu tiên dữ liệu được truy cập thường xuyên nhất và giới hạn khối lượng để không làm chậm quá trình khởi động. Cân nhắc warming bất đồng bộ cho khối lượng dữ liệu lớn.
