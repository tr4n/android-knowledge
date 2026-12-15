# 19. Kiểm thử Spring Boot

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 30 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#407** (`Mid-level`) — Annotation nào được dùng để tải toàn bộ context của Spring Boot cho một integration test?
- **#408** (`Mid-level`) — Test slicing trong Spring Boot là gì?
- **#409** (`Mid-level`) — Annotation nào được dùng để chỉ kiểm thử một controller Spring MVC?
- **#410** (`Mid-level`) — @MockitoBean làm gì trong một test Spring Boot?
- **#411** (`Mid-level`) — Đối tượng nào được dùng để mô phỏng các request HTTP trong một test với @WebMvcTest?
- **#412** (`Mid-level`) — Annotation nào được dùng để chỉ kiểm thử các JPA repository?
- **#413** (`Mid-level`) — Sự khác biệt giữa @SpringBootTest và @WebMvcTest là gì?
- **#414** (`Mid-level`) — @AutoConfigureMockMvc làm gì trong một test Spring Boot?
- **#415** (`Mid-level`) — Làm thế nào để test một endpoint REST GET với MockMvc để xác minh trạng thái HTTP 200?
- **#416** (`Mid-level`) — Đặc điểm của @DataJpaTest liên quan đến transaction là gì?
- **#417** (`Mid-level`) — Spring Boot 4.2 đánh dấu TestRestTemplate là deprecated. Một test @SpringBootTest(webEnvironment = RANDOM_PORT) của ứng dụng servlet nên dùng client nào để gọi server đang chạy mà không cần stack reactive?
- **#418** (`Mid-level`) — @SpringBootTest dùng môi trường web nào khi không chỉ định webEnvironment?
- **#419** (`Mid-level`) — Sử dụng annotation nào để định nghĩa các bean chỉ dành riêng cho một test?
- **#420** (`Mid-level`) — Làm thế nào để xác minh nội dung JSON của một phản hồi với MockMvc?
- **#421** (`Mid-level`) — Làm thế nào để gửi phần thân yêu cầu JSON đến một endpoint POST với MockMvc?
- **#422** (`Mid-level`) — Sử dụng annotation nào để kích hoạt một Spring profile cụ thể trong một test?
- **#423** (`Mid-level`) — Làm thế nào để ghi đè các thuộc tính riêng cho một test với Spring Boot?
- **#424** (`Mid-level`) — Nhiều lớp @WebMvcTest mock cùng một service bằng @MockitoBean, nhưng mỗi lớp khai báo trường với một tên khác nhau. Hệ quả là gì?
- **#425** (`Mid-level`) — Một test @Transactional dùng @SpringBootTest(webEnvironment = RANDOM_PORT) và gọi một endpoint lưu dữ liệu. Tại sao dữ liệu đó không bị rollback?
- **#426** (`Mid-level`) — Làm thế nào để tiêm cổng thực tế của máy chủ nhúng được khởi động bởi @SpringBootTest(webEnvironment = RANDOM_PORT)?
- **#427** (`Mid-level`) — Sử dụng thư viện nào để kiểm thử với cơ sở dữ liệu Docker thực trong Spring Boot?
- **#428** (`Mid-level`) — Với Testcontainers trong một test Spring Boot, annotation nào đặt trên một container PostgreSQL cho phép Spring Boot suy ra cấu hình DataSource từ nó mà không cần tự đăng ký bất kỳ thuộc tính nào?
- **#429** (`Mid-level`) — Một @DataJpaTest có H2 trên classpath test, nhưng nó phải chạy với DataSource PostgreSQL được cấu hình trong các thuộc tính của ứng dụng. Cần thêm gì?
- **#430** (`Mid-level`) — Làm thế nào để giới hạn @WebMvcTest chỉ nạp một controller cụ thể?
- **#431** (`Mid-level`) — MockMvcTester mang lại gì so với việc dùng trực tiếp MockMvc trong một bài kiểm thử Spring Boot?
- **#432** (`Mid-level`) — Sử dụng đối tượng nào để kiểm thử các endpoint phản ứng (WebFlux) trong Spring Boot?
- **#433** (`Mid-level`) — Làm thế nào để xác minh rằng một endpoint MockMvc trả về một mảng JSON có ít nhất 3 phần tử?
- **#434** (`Mid-level`) — Trong một bài kiểm thử Spring Boot, cần giữ bean service thật nhưng stub một trong các phương thức của nó. Annotation nào phù hợp?
- **#435** (`Mid-level`) — Trong một bài kiểm thử @DataJpaTest, làm thế nào để vô hiệu hóa rollback tự động cho một bài kiểm thử cụ thể?
- **#436** (`Mid-level`) — Thực hành tốt nhất để tổ chức các bài kiểm thử của một ứng dụng Spring Boot theo kim tự tháp kiểm thử là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #407. Annotation nào được dùng để tải toàn bộ context của Spring Boot cho một integration test?
**Mức độ:** `Mid-level`

@SpringBootTest tải toàn bộ context của ứng dụng, bao gồm tất cả bean và auto-configuration. Annotation này được dùng cho các integration test cần toàn bộ ứng dụng. @WebMvcTest và @DataJpaTest chỉ tải một phần context (test slicing), trong khi @ContextConfiguration là annotation cấp thấp hơn để cấu hình context thủ công (phức tạp hơn).

### #408. Test slicing trong Spring Boot là gì?
**Mức độ:** `Mid-level`

Test slicing nghĩa là chỉ tải một phần cụ thể của Spring context để tăng tốc các test. Ví dụ, @WebMvcTest chỉ tải các web component (controller, filter), trong khi @DataJpaTest chỉ tải các JPA repository. Điều này giảm thời gian khởi động và cải thiện hiệu năng test bằng cách tránh tải các bean không cần thiết.

### #409. Annotation nào được dùng để chỉ kiểm thử một controller Spring MVC?
**Mức độ:** `Mid-level`

@WebMvcTest là slice dành cho các controller Spring MVC: nó thiết lập hạ tầng MVC và MockMvc mà không tải các service hay repository. @SpringBootTest khởi động toàn bộ ứng dụng, @DataJpaTest nhắm vào repository, và @RestClientTest kiểm thử code gọi các APIs từ xa thông qua RestClient.Builder với MockRestServiceServer.

### #410. @MockitoBean làm gì trong một test Spring Boot?
**Mức độ:** `Mid-level`

@MockitoBean, do Spring Framework cung cấp, đăng ký một mock Mockito thay cho bean tương ứng, nên mọi bean phụ thuộc vào nó đều nhận được mock. Nó thay thế @MockBean của Spring Boot, vốn đã bị loại bỏ trong Spring Boot 4.0. Một @Mock thông thường nằm ngoài context, @InjectMocks inject các mock vào một instance duy nhất, và không có gì ở đây làm cho một bean trở thành tùy chọn.

### #411. Đối tượng nào được dùng để mô phỏng các request HTTP trong một test với @WebMvcTest?
**Mức độ:** `Mid-level`

MockMvc gửi các request qua DispatcherServlet trong một môi trường servlet giả lập, nhờ đó mapping, validation và chuyển đổi JSON đều được kiểm thử mà không cần server, và @WebMvcTest tự động cấu hình nó. TestRestTemplate cần một server đang chạy và đã bị deprecated trong Spring Boot 4.2, RestTemplate là một client dùng cho production, và HttpServletRequest chỉ là kiểu request của servlet.

### #412. Annotation nào được dùng để chỉ kiểm thử các JPA repository?
**Mức độ:** `Mid-level`

@DataJpaTest quét các lớp @Entity và cấu hình các repository Spring Data JPA, cùng với một cơ sở dữ liệu nhúng nếu có trên classpath, mà không tải các service hay controller. @WebMvcTest nhắm vào tầng web, @SpringBootTest khởi động toàn bộ ứng dụng, và @JdbcTest cấu hình hỗ trợ JDBC thuần như JdbcTemplate mà không có JPA.

### #413. Sự khác biệt giữa @SpringBootTest và @WebMvcTest là gì?
**Mức độ:** `Mid-level`

@SpringBootTest tải toàn bộ context với tất cả các bean (dùng cho các integration test end-to-end), trong khi @WebMvcTest chỉ tải các web component để kiểm thử controller một cách cô lập và nhanh hơn. @WebMvcTest nhanh hơn vì nó chỉ tải một phần context (test slicing), trong khi @SpringBootTest tải toàn bộ hệ sinh thái của ứng dụng.

### #414. @AutoConfigureMockMvc làm gì trong một test Spring Boot?
**Mức độ:** `Mid-level`

@AutoConfigureMockMvc tự động cấu hình và inject MockMvc vào context của test. Annotation này hữu ích khi dùng với @SpringBootTest để thêm MockMvc vào context đầy đủ (vì chỉ riêng @SpringBootTest không cấu hình MockMvc). @WebMvcTest đã tự động cấu hình MockMvc rồi, nên @AutoConfigureMockMvc không cần thiết trong trường hợp đó.

### #415. Làm thế nào để test một endpoint REST GET với MockMvc để xác minh trạng thái HTTP 200?
**Mức độ:** `Mid-level`

Phương thức perform() thực thi một yêu cầu HTTP mô phỏng, get() chỉ định endpoint, và andExpect(status().isOk()) xác minh trạng thái HTTP 200. Đây là mẫu chuẩn với MockMvc để test các endpoint REST. andExpect(content().equals(200)) là sai vì equals() mong đợi nội dung văn bản, assertThat(response.getStatus()).isEqualTo(200) không dùng API fluent của MockMvc, và verify(mockMvc).get() là cú pháp Mockito (không phải MockMvc).

### #416. Đặc điểm của @DataJpaTest liên quan đến transaction là gì?
**Mức độ:** `Mid-level`

@DataJpaTest làm cho mỗi phương thức test trở thành transactional và thực hiện rollback tự động sau mỗi test. Điều này đảm bảo sự cô lập của các test (dữ liệu tạo ra trong một test không tồn tại cho các test tiếp theo) và tránh làm bẩn cơ sở dữ liệu. Do đó các test được dọn dẹp tự động mà không cần mã bổ sung. Cách tiếp cận này lý tưởng để test các JPA repository một cách cô lập.

### #417. Spring Boot 4.2 đánh dấu TestRestTemplate là deprecated. Một test @SpringBootTest(webEnvironment = RANDOM_PORT) của ứng dụng servlet nên dùng client nào để gọi server đang chạy mà không cần stack reactive?
**Mức độ:** `Mid-level`

RestTestClient, được thêm vào trong Spring Framework 7, bọc RestClient bằng một lớp giao diện dành cho test và không cần stack reactive: với @AutoConfigureRestTestClient, nó nhắm tới server đang chạy. WebTestClient cần spring-webflux trên classpath, MockMvcTester không bao giờ rời khỏi môi trường mock, và RestTemplateBuilder tạo ra một client production mà phần hỗ trợ đã bị deprecated trong Spring Boot 4.2.

### #418. @SpringBootTest dùng môi trường web nào khi không chỉ định webEnvironment?
**Mức độ:** `Mid-level`

MOCK là giá trị mặc định: nó tải một ApplicationContext web với môi trường servlet giả lập và không khởi động server nhúng nào, nên các yêu cầu đi qua MockMvc hoặc một client gắn với nó. RANDOM_PORT và DEFINED_PORT khởi động một server thực, còn NONE hoàn toàn không tạo môi trường web.

### #419. Sử dụng annotation nào để định nghĩa các bean chỉ dành riêng cho một test?
**Mức độ:** `Mid-level`

@TestConfiguration khai báo các bean bổ sung hoặc ghi đè dành cho test. Khác với một lớp @Configuration lồng nhau, vốn được dùng thay cho cấu hình chính của ứng dụng, một @TestConfiguration lồng nhau được dùng thêm vào cấu hình đó. @ImportAutoConfiguration chỉ import các lớp auto-configuration, và @MockitoBean cung cấp một mock Mockito chứ không phải một bean thực sự.

### #420. Làm thế nào để xác minh nội dung JSON của một phản hồi với MockMvc?
**Mức độ:** `Mid-level`

Phương thức andExpect(jsonPath("$.name").value("John")) sử dụng JsonPath để duyệt JSON phản hồi và xác minh một giá trị cụ thể. JsonPath là cú pháp chuẩn để truy cập các phần tử JSON ($.name truy cập trường name ở gốc). andExpect(content().string("name: John")) xác minh nội dung văn bản thô (không phải JSON), assertEquals() không dùng API fluent của MockMvc, và verify() là cú pháp Mockito (không phải MockMvc).

### #421. Làm thế nào để gửi phần thân yêu cầu JSON đến một endpoint POST với MockMvc?
**Mức độ:** `Mid-level`

contentType(MediaType.APPLICATION_JSON) thiết lập header Content-Type mà @RequestBody dựa vào để chọn message converter JSON, và content() mang phần thân. accept() chỉ thiết lập header Accept, characterEncoding() không thiết lập content type, và param() gửi một tham số yêu cầu thay vì phần thân.

### #422. Sử dụng annotation nào để kích hoạt một Spring profile cụ thể trong một test?
**Mức độ:** `Mid-level`

@ActiveProfiles thiết lập các profile định nghĩa bean đang hoạt động cho ApplicationContext của test, nên @ActiveProfiles("test") đăng ký các bean của profile test và nạp application-test.yml. @Profile chỉ quy định khi nào một bean được đăng ký, còn @IfProfileValue, một annotation JUnit 4 đã bị deprecated trong Spring Framework 7, bật hoặc bỏ qua một test dựa trên giá trị từ ProfileValueSource.

### #423. Làm thế nào để ghi đè các thuộc tính riêng cho một test với Spring Boot?
**Mức độ:** `Mid-level`

@TestPropertySource cho phép ghi đè các thuộc tính cho một test cụ thể. Bạn có thể chỉ định một file properties (locations) hoặc định nghĩa các thuộc tính inline (properties = {"server.port=8081"}). Điều này ghi đè các thuộc tính từ các file application.properties/yml cho test đó. @Value tiêm một thuộc tính (không ghi đè nó), @PropertySource nạp một file properties trong môi trường production (không phải cho test), và application-test.yml yêu cầu @ActiveProfiles("test") (không tự động).

### #424. Nhiều lớp @WebMvcTest mock cùng một service bằng @MockitoBean, nhưng mỗi lớp khai báo trường với một tên khác nhau. Hệ quả là gì?
**Mức độ:** `Mid-level`

Spring cache các context test theo toàn bộ cấu hình của chúng, và các bean override là một phần của cấu hình đó. Tài liệu của Framework nêu rõ rằng các qualifier, bao gồm cả tên trường, quyết định có cần một context riêng hay không, nên việc mock cùng một bean dưới các tên khác nhau buộc phải khởi động thêm context. Đặt tên các trường như vậy một cách nhất quán giúp cache phát huy hiệu quả.

### #425. Một test @Transactional dùng @SpringBootTest(webEnvironment = RANDOM_PORT) và gọi một endpoint lưu dữ liệu. Tại sao dữ liệu đó không bị rollback?
**Mức độ:** `Mid-level`

Với RANDOM_PORT hoặc DEFINED_PORT, HTTP client và máy chủ chạy trên các thread riêng biệt, nên request được thực thi trong transaction riêng mà rollback của test không thể chạm tới. Bản thân transaction của test vẫn được rollback; chỉ những gì máy chủ đã làm trong transaction riêng của nó là còn lại trong cơ sở dữ liệu.

### #426. Làm thế nào để tiêm cổng thực tế của máy chủ nhúng được khởi động bởi @SpringBootTest(webEnvironment = RANDOM_PORT)?
**Mức độ:** `Mid-level`

@LocalServerPort tiêm cổng mà máy chủ nhúng thực sự đã bind vào, điều cần thiết để xây dựng các URLs tuyệt đối. Thuộc tính server.port và ServerProperties chứa giá trị đã cấu hình, không phải cổng được chọn lúc khởi động, và không thể autowire một trường int vì không tồn tại bean nào như vậy.

### #427. Sử dụng thư viện nào để kiểm thử với cơ sở dữ liệu Docker thực trong Spring Boot?
**Mức độ:** `Mid-level`

Testcontainers khởi động các container Docker dùng một lần như PostgreSQL, MySQL hay Kafka từ code test, nhờ đó các kiểm thử tích hợp chạy trên cùng engine như production, với đúng dialect SQL và các kiểu dữ liệu của nó. H2 là một cơ sở dữ liệu trong bộ nhớ chỉ mô phỏng các engine khác, Flyway chạy các migration schema, và EmbeddedDatabase là interface của Spring dành cho các cơ sở dữ liệu nhúng.

### #428. Với Testcontainers trong một test Spring Boot, annotation nào đặt trên một container PostgreSQL cho phép Spring Boot suy ra cấu hình DataSource từ nó mà không cần tự đăng ký bất kỳ thuộc tính nào?
**Mức độ:** `Mid-level`

@ServiceConnection, từ spring-boot-testcontainers, tạo connection details từ container đang chạy, và chúng được ưu tiên hơn các thuộc tính spring.datasource. @DynamicPropertySource là một cách thay thế dài dòng hơn, trong đó từng thuộc tính được đăng ký trong một phương thức static, @Container chỉ quản lý vòng đời của container, và @AutoConfigureTestDatabase không đọc gì từ container.

### #429. Một @DataJpaTest có H2 trên classpath test, nhưng nó phải chạy với DataSource PostgreSQL được cấu hình trong các thuộc tính của ứng dụng. Cần thêm gì?
**Mức độ:** `Mid-level`

@DataJpaTest áp dụng @AutoConfigureTestDatabase, annotation này theo mặc định thay thế DataSource được cấu hình trong các thuộc tính của ứng dụng bằng một cơ sở dữ liệu nhúng nếu có trên classpath. Replace.NONE giữ nguyên DataSource đã cấu hình. Kích hoạt một profile, thiết lập spring.jpa.database hay import lại auto-configuration của DataSource đều không ngăn được việc thay thế đó.

### #430. Làm thế nào để giới hạn @WebMvcTest chỉ nạp một controller cụ thể?
**Mức độ:** `Mid-level`

Truyền lớp controller vào @WebMvcTest giới hạn slice chỉ ở controller đó trong khi vẫn nạp các thành phần web như @ControllerAdvice, filters và converters. @Import thêm một bean nhưng mọi controller vẫn được quét, useDefaultFilters = false bỏ các include mặc định, và @SpringBootTest(classes) đăng ký lớp đó mà không có MVC slice.

### #431. MockMvcTester mang lại gì so với việc dùng trực tiếp MockMvc trong một bài kiểm thử Spring Boot?
**Mức độ:** `Mid-level`

MockMvcTester bọc MockMvc và cung cấp kết quả thông qua AssertJ, nên status, headers và phần thân JSON được kiểm tra bằng các assertion dạng fluent thay vì ResultMatchers của Hamcrest. Nó vẫn dùng môi trường servlet giả lập mà không có máy chủ nào, nó nhắm vào Spring MVC chứ không phải WebFlux, và nó không bao giờ tạo mock cho các thành phần cộng tác.

### #432. Sử dụng đối tượng nào để kiểm thử các endpoint phản ứng (WebFlux) trong Spring Boot?
**Mức độ:** `Mid-level`

WebTestClient là client kiểm thử được xây dựng cho WebFlux: nó có thể gắn với một controller, một router function hoặc một máy chủ đang chạy, và kiểm tra status, headers cùng phần thân đã giải mã. MockMvc và MockMvcTester điều khiển DispatcherServlet của servlet, nên chúng không thể chạy các handler WebFlux, còn MockServerHttpRequest chỉ tạo một đối tượng yêu cầu cho các bài kiểm thử cấp thấp hơn.

### #433. Làm thế nào để xác minh rằng một endpoint MockMvc trả về một mảng JSON có ít nhất 3 phần tử?
**Mức độ:** `Mid-level`

Cú pháp jsonPath("$") truy cập gốc của JSON, và hasSize(greaterThanOrEqualTo(3)) xác minh rằng mảng chứa ít nhất 3 phần tử bằng các Hamcrest matchers. Khẳng định này được dùng với andExpect() trong MockMvc. jsonPath("$.length") tồn tại nhưng cú pháp đúng dùng hasSize(), content().json() so sánh toàn bộ JSON (không phải kích thước), và assertTrue() không sử dụng API MockMvc trôi chảy.

### #434. Trong một bài kiểm thử Spring Boot, cần giữ bean service thật nhưng stub một trong các phương thức của nó. Annotation nào phù hợp?
**Mức độ:** `Mid-level`

@MockitoSpyBean bọc bean hiện có trong một spy Mockito, nên các phương thức không được stub sẽ chạy code thật trong khi những phương thức được chọn có thể được stub hoặc verify, và mọi bean phụ thuộc đều nhận spy. @MockitoBean loại bỏ phần cài đặt thật, @Spy kèm @InjectMocks hoạt động bên ngoài context Spring, và @TestBean thay vào một instance từ một factory method.

### #435. Trong một bài kiểm thử @DataJpaTest, làm thế nào để vô hiệu hóa rollback tự động cho một bài kiểm thử cụ thể?
**Mức độ:** `Mid-level`

@Commit, tương đương với @Rollback(false), yêu cầu TestContext framework commit giao dịch do test quản lý thay vì rollback nó, cho một phương thức hoặc cả một lớp. readOnly = false vốn đã là giá trị mặc định và không thay đổi gì, @DirtiesContext dựng lại context mà không động đến giao dịch, và @AfterTransaction chỉ chạy một phương thức sau khi giao dịch kết thúc.

### #436. Thực hành tốt nhất để tổ chức các bài kiểm thử của một ứng dụng Spring Boot theo kim tự tháp kiểm thử là gì?
**Mức độ:** `Mid-level`

Kim tự tháp kiểm thử khuyến nghị phần lớn là các bài kiểm thử đơn vị (nhanh, độc lập, không có Spring), ít hơn là các bài kiểm thử tích hợp (với @WebMvcTest, @DataJpaTest), và một số bài kiểm thử đầu-cuối (@SpringBootTest với máy chủ thực). Cách tiếp cận này cân bằng giữa tốc độ thực thi và sự tin cậy vào hệ thống. Quá nhiều bài kiểm thử E2E sẽ làm chậm bộ kiểm thử, quá ít bài kiểm thử đơn vị sẽ giảm độ bao phủ và tính độc lập. Mục tiêu là có một nền tảng vững chắc gồm các bài kiểm thử đơn vị nhanh, được bổ sung bằng các bài kiểm thử tích hợp có trọng tâm.
