# 01. Spring Core - IoC & DI

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Inversion of Control (IoC) trong Spring là gì?
- **#2** (`Junior`) — Bean trong Spring là gì?
- **#3** (`Junior`) — Mục đích của annotation @Component là gì?
- **#4** (`Junior`) — Ba loại dependency injection trong Spring là gì?
- **#5** (`Junior`) — Annotation @Autowired hoạt động như thế nào?
- **#6** (`Junior`) — Tại sao nên ưu tiên constructor injection hơn setter injection?
- **#7** (`Junior`) — Khi nào nên dùng @Qualifier với @Autowired?
- **#8** (`Junior`) — Sự khác biệt giữa scope singleton và prototype là gì?
- **#9** (`Junior`) — Mục đích của annotation @Configuration là gì?
- **#10** (`Junior`) — Annotation @Bean khác với @Component như thế nào?
- **#11** (`Junior`) — Annotation nào bật component scanning trong Spring?
- **#12** (`Junior`) — Mục đích của annotation @Primary là gì?
- **#13** (`Junior`) — Annotation @Lazy có tác dụng gì đối với một bean?
- **#14** (`Junior`) — ApplicationContext trong Spring là gì?
- **#15** (`Junior`) — Những annotation nào cho phép thực thi mã khi khởi tạo và hủy bean?
- **#16** (`Junior`) — Trong một ứng dụng Spring Boot với cấu hình mặc định, điều gì xảy ra khi hai singleton bean phụ thuộc lẫn nhau qua field injection?
- **#17** (`Junior`) — Annotation @Value dùng để làm gì?
- **#18** (`Junior`) — Sự khác biệt giữa @Service và @Repository là gì?
- **#19** (`Junior`) — Làm thế nào để định nghĩa một bean với scope prototype?
- **#20** (`Junior`) — Sự khác biệt chính giữa BeanFactory và ApplicationContext là gì?
- **#21** (`Junior`) — Tại sao nên dùng @Service hoặc @Repository thay vì @Component trực tiếp?
- **#22** (`Junior`) — Làm thế nào để xử lý một dependency tùy chọn với @Autowired?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Inversion of Control (IoC) trong Spring là gì?
**Mức độ:** `Junior`

IoC là một nguyên tắc trong đó framework Spring quản lý việc tạo và vòng đời của đối tượng, thay vì developer. Điều này đảo ngược luồng điều khiển truyền thống nơi mã ứng dụng trực tiếp khởi tạo các dependency của nó. Spring sử dụng một IoC container để quản lý các bean và dependency của chúng một cách khai báo.

### #2. Bean trong Spring là gì?
**Mức độ:** `Junior`

Bean là một đối tượng được quản lý bởi Spring IoC container. Nó được Spring khởi tạo, cấu hình và lắp ráp theo metadata cấu hình (annotation, XML hoặc Java config). Bean là cốt lõi của một ứng dụng Spring và hưởng lợi từ dependency injection.

### #3. Mục đích của annotation @Component là gì?
**Mức độ:** `Junior`

Annotation @Component đánh dấu một class là một Spring bean để được tự động phát hiện trong quá trình component scanning được kích hoạt bởi @ComponentScan. Spring tạo một instance của class này và đặt nó vào IoC container với tên mặc định (tên class theo camelCase). Đây là annotation stereotype tổng quát mà từ đó @Service, @Repository và @Controller dẫn xuất để mang lại ngữ nghĩa nghiệp vụ cụ thể.

### #4. Ba loại dependency injection trong Spring là gì?
**Mức độ:** `Junior`

Spring hỗ trợ ba loại injection: constructor injection (được khuyến nghị cho các dependency bắt buộc vì đảm bảo tính bất biến), setter injection (cho các dependency tùy chọn với giá trị mặc định) và field injection với @Autowired (tiện lợi nhưng khó test hơn vì cần reflection). Constructor injection là best practice hiện đại vì nó giúp dễ dàng unit test mà không cần framework và làm cho các dependency rõ ràng.

### #5. Annotation @Autowired hoạt động như thế nào?
**Mức độ:** `Junior`

Annotation @Autowired yêu cầu Spring tự động inject một dependency bằng cách tìm kiếm một bean tương thích theo kiểu trong container. Nếu tồn tại nhiều ứng viên, Spring có thể ném ra NoUniqueBeanDefinitionException. Nó có thể được kết hợp với @Qualifier để chỉ định bean chính xác.

### #6. Tại sao nên ưu tiên constructor injection hơn setter injection?
**Mức độ:** `Junior`

Constructor injection buộc phải cung cấp các dependency bắt buộc ngay khi tạo, nên đối tượng được trả về đã khởi tạo đầy đủ và các field của nó có thể là final. Setter injection phù hợp với các dependency tùy chọn có giá trị mặc định hợp lý, và cho phép inject lại một dependency sau này, điều mà constructor injection không làm được.

### #7. Khi nào nên dùng @Qualifier với @Autowired?
**Mức độ:** `Junior`

Annotation @Qualifier chỉ định bean nào sẽ được inject khi có nhiều ứng viên cùng kiểu tồn tại trong container. Ví dụ, nếu hai bean triển khai cùng một interface, @Qualifier với tên bean sẽ giải quyết sự mơ hồ và tránh NoUniqueBeanDefinitionException.

### #8. Sự khác biệt giữa scope singleton và prototype là gì?
**Mức độ:** `Junior`

Một bean singleton (scope mặc định) được tạo một lần cho mỗi Spring container và được chia sẻ qua tất cả các lần inject. Một bean prototype tạo một instance mới cho mỗi yêu cầu inject. Singleton phù hợp với các đối tượng stateless, prototype phù hợp với các đối tượng stateful hoặc có trạng thái tạm thời.

### #9. Mục đích của annotation @Configuration là gì?
**Mức độ:** `Junior`

Annotation @Configuration đánh dấu một class là nguồn của các định nghĩa bean thông qua các phương thức @Bean. Nó thay thế cấu hình XML truyền thống bằng cách tiếp cận Java. Spring xử lý các class này qua CGLIB để chặn các lời gọi phương thức @Bean và đảm bảo hành vi singleton.

### #10. Annotation @Bean khác với @Component như thế nào?
**Mức độ:** `Junior`

Annotation @Bean được áp dụng cho các phương thức trong một class @Configuration để tạo bean thủ công, hữu ích cho các class của bên thứ ba hoặc cấu hình phức tạp. Annotation @Component được áp dụng cho các class để tự động phát hiện. @Bean cung cấp nhiều quyền kiểm soát hơn đối với việc khởi tạo và cấu hình.

### #11. Annotation nào bật component scanning trong Spring?
**Mức độ:** `Junior`

Annotation @ComponentScan bật tính năng tự động phát hiện các bean được annotate bằng @Component và các dẫn xuất của nó (@Service, @Repository, @Controller). Nó chỉ định các package cần quét. Spring Boot dùng @SpringBootApplication, mặc định bao gồm @ComponentScan từ package của class chính.

### #12. Mục đích của annotation @Primary là gì?
**Mức độ:** `Junior`

Annotation @Primary chỉ định bean được ưu tiên khi tồn tại nhiều ứng viên cùng kiểu, mà không cần dùng @Qualifier. Nếu lần inject không chỉ định qualifier, Spring sẽ chọn bean @Primary. Nó hữu ích để định nghĩa một implementation mặc định trong khi vẫn giữ các lựa chọn thay thế.

### #13. Annotation @Lazy có tác dụng gì đối với một bean?
**Mức độ:** `Junior`

Annotation @Lazy trì hoãn việc khởi tạo bean cho đến lần sử dụng đầu tiên, thay vì khởi tạo khi container khởi động. Điều này giảm thời gian khởi động và mức tiêu thụ bộ nhớ ban đầu, hữu ích cho các bean tốn kém hoặc ít được dùng. Mặc định, các bean singleton được eagerly initialized.

### #14. ApplicationContext trong Spring là gì?
**Mức độ:** `Junior`

ApplicationContext là IoC container trung tâm của Spring, quản lý các bean, dependency và vòng đời của chúng. Nó mở rộng BeanFactory với các tính năng bổ sung: quốc tế hóa, event publishing, tải resource. Có nhiều implementation như AnnotationConfigApplicationContext hoặc ClassPathXmlApplicationContext.

### #15. Những annotation nào cho phép thực thi mã khi khởi tạo và hủy bean?
**Mức độ:** `Junior`

@PostConstruct chạy sau khi các dependency được inject và @PreDestroy chạy trước khi container hủy bean. Cả hai đều thuộc jakarta.annotation; Spring Framework 7 không còn nhận diện các phiên bản javax cũ. @BeforeEach và @AfterEach là các hook test của JUnit, còn @DependsOn, @Lazy, @Order và @Priority chỉ ảnh hưởng đến thứ tự hoặc thời điểm.

### #16. Trong một ứng dụng Spring Boot với cấu hình mặc định, điều gì xảy ra khi hai singleton bean phụ thuộc lẫn nhau qua field injection?
**Mức độ:** `Junior`

Trong Spring Boot, spring.main.allow-circular-references mặc định là false, nên một vòng lặp giữa các bean khiến quá trình khởi động thất bại, ngay cả với field injection hoặc setter injection. Spring Framework thuần vẫn có thể giải quyết các vòng lặp singleton như vậy thông qua early reference. Cách khắc phục thực sự là thiết kế lại các bean để loại bỏ vòng lặp.

### #17. Annotation @Value dùng để làm gì?
**Mức độ:** `Junior`

Annotation @Value chèn các giá trị từ file property, biến môi trường hoặc biểu thức SpEL vào các field hoặc tham số. Nó dùng cú pháp ${property.name} cho property và #{expression} cho SpEL. Hữu ích để đưa cấu hình ra bên ngoài mà không hardcode giá trị.

### #18. Sự khác biệt giữa @Service và @Repository là gì?
**Mức độ:** `Junior`

Cả hai đều là các đặc biệt hóa của @Component với ngữ nghĩa khác nhau. @Service đánh dấu tầng nghiệp vụ (business logic), trong khi @Repository đánh dấu tầng truy cập dữ liệu (DAO). @Repository được hưởng lợi từ việc tự động chuyển đổi các persistence exception thành Spring DataAccessException, điều mà @Service không cung cấp. Điều này giúp việc xử lý lỗi cơ sở dữ liệu thống nhất hơn.

### #19. Làm thế nào để định nghĩa một bean với scope prototype?
**Mức độ:** `Junior`

Một prototype bean được khai báo bằng @Scope đặt là prototype, trên một class @Component hoặc một method @Bean. Khi đó container tạo một instance mới cho mỗi lần inject hoặc gọi getBean() và không gọi các callback hủy của nó. Ngược lại, @RequestScope gắn một instance với mỗi HTTP request.

### #20. Sự khác biệt chính giữa BeanFactory và ApplicationContext là gì?
**Mức độ:** `Junior`

BeanFactory là IoC container cơ bản với các tính năng tối thiểu (mặc định lazy loading). ApplicationContext mở rộng BeanFactory với eager initialization các singleton, event publishing, quốc tế hóa và tải resource. ApplicationContext được khuyến nghị cho ứng dụng thực tế, BeanFactory cho môi trường bị hạn chế bộ nhớ nghiêm trọng.

### #21. Tại sao nên dùng @Service hoặc @Repository thay vì @Component trực tiếp?
**Mức độ:** `Junior`

Các annotation stereotype (@Service, @Repository, @Controller) mang lại ngữ nghĩa rõ ràng cho kiến trúc phân lớp và giúp đọc mã dễ hơn. @Repository bật tính năng exception translation. Các aspect AOP hoặc xử lý cụ thể có thể nhắm đến các annotation này. Điều này cải thiện khả năng bảo trì và tuân theo các best practice về kiến trúc.

### #22. Làm thế nào để xử lý một dependency tùy chọn với @Autowired?
**Mức độ:** `Junior`

Với @Autowired(required = false), Spring đơn giản bỏ qua điểm inject khi không có bean nào khớp, nên field vẫn giữ giá trị mặc định của nó. Optional<T> và tham số @Nullable là những cách khác để thể hiện điều này. @Qualifier chỉ chọn trong số các ứng viên đang có và không bao giờ biến một dependency thành tùy chọn.
