# 20. Profiles và Environment

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#437** (`Mid-level`) — Điều gì xảy ra với các phương thức @Bean của một lớp @Configuration được annotation @Profile("dev") khi chỉ có prod đang hoạt động?
- **#438** (`Mid-level`) — Thuộc tính nào kích hoạt một profile Spring Boot khi ứng dụng khởi động?
- **#439** (`Mid-level`) — Đặt tên cho tệp cấu hình riêng cho profile 'production' như thế nào?
- **#440** (`Mid-level`) — Sự khác biệt giữa spring.profiles.active và spring.profiles.include là gì?
- **#441** (`Mid-level`) — Interface Environment trong Spring là gì?
- **#442** (`Mid-level`) — Làm thế nào để kích hoạt nhiều profile cùng lúc trong application.yml?
- **#443** (`Mid-level`) — Annotation nào thêm một tệp .properties tùy chỉnh vào Environment của Spring?
- **#444** (`Mid-level`) — Một default profile tên dev đã được cấu hình. Điều gì xảy ra khi ứng dụng khởi động với --spring.profiles.active=prod?
- **#445** (`Mid-level`) — Làm thế nào để vô hiệu hóa một bean cho một profile cụ thể với @Profile?
- **#446** (`Mid-level`) — Profile group trong Spring Boot 2.4+ là gì?
- **#447** (`Mid-level`) — Làm thế nào để kích hoạt một profile trong integration test của Spring Boot?
- **#448** (`Mid-level`) — Mối quan hệ giữa Environment và PropertyResolver trong Spring là gì?
- **#449** (`Mid-level`) — Làm thế nào để kích hoạt có điều kiện một cấu hình YAML cho một profile cụ thể?
- **#450** (`Mid-level`) — Điều kiện nào chỉ đăng ký một bean khi feature.payments.enabled=true được thiết lập?
- **#451** (`Mid-level`) — Làm thế nào để định nghĩa một profile mặc định nếu không có profile nào được kích hoạt rõ ràng?
- **#452** (`Mid-level`) — Spring Boot tải các tệp cấu hình cho profile theo thứ tự nào?
- **#453** (`Mid-level`) — Làm thế nào để kết hợp nhiều profile với logic OR trong @Profile?
- **#454** (`Mid-level`) — Phương thức nào của interface Environment kiểm tra xem một profile có đang hoạt động hay không?
- **#455** (`Mid-level`) — Điều gì xảy ra nếu application-prod.yml chứa spring.profiles.active: metrics?
- **#456** (`Mid-level`) — Cách tổ chức profile nào dễ mở rộng nhất trong một ứng dụng Spring Boot đa môi trường?

---

## Câu hỏi & Câu trả lời nhanh

### #437. Điều gì xảy ra với các phương thức @Bean của một lớp @Configuration được annotation @Profile("dev") khi chỉ có prod đang hoạt động?
**Mức độ:** `Mid-level`

@Profile trên một lớp @Configuration là điều kiện áp dụng cho toàn bộ lớp. Khi không có profile nào của nó đang hoạt động, lớp đó hoàn toàn không được xử lý, nên không phương thức @Bean nào của nó được chạy, bất kể chúng mang annotation gì. Đó là lý do việc gom các bean riêng cho từng môi trường vào một lớp cấu hình gắn profile là một pattern phổ biến.

### #438. Thuộc tính nào kích hoạt một profile Spring Boot khi ứng dụng khởi động?
**Mức độ:** `Mid-level`

Thuộc tính spring.profiles.active kích hoạt một hoặc nhiều profile khi khởi động. Nó có thể được định nghĩa trong application.yml, qua dòng lệnh (--spring.profiles.active=prod), hoặc thông qua biến môi trường. Thuộc tính này là phương pháp chuẩn để chọn môi trường thực thi (dev, test, prod).

### #439. Đặt tên cho tệp cấu hình riêng cho profile 'production' như thế nào?
**Mức độ:** `Mid-level`

Các tệp cấu hình riêng theo profile tuân theo mẫu application-{profile}.yml hoặc application-{profile}.properties. Đối với profile 'production', tệp sẽ là application-production.yml. Các tệp này ghi đè các thuộc tính của tệp application.yml chính khi profile tương ứng được kích hoạt.

### #440. Sự khác biệt giữa spring.profiles.active và spring.profiles.include là gì?
**Mức độ:** `Mid-level`

spring.profiles.include thêm các profile bên cạnh các profile từ spring.profiles.active, nên chúng vẫn hoạt động kể cả khi danh sách active bị thay thế trên dòng lệnh. Các profile được include được thêm vào trước các profile active, và vì profile sau cùng thắng, các profile active được ưu tiên khi giá trị xung đột.

### #441. Interface Environment trong Spring là gì?
**Mức độ:** `Mid-level`

Interface Environment đại diện cho môi trường thực thi của ứng dụng Spring. Nó cung cấp quyền truy cập vào các profile đang hoạt động (getActiveProfiles()), các thuộc tính cấu hình (getProperty()) và kiểm tra profile (acceptsProfiles()). Đây là sự trừu tượng hóa trung tâm cho mọi thứ liên quan đến môi trường thực thi.

### #442. Làm thế nào để kích hoạt nhiều profile cùng lúc trong application.yml?
**Mức độ:** `Mid-level`

spring.profiles.active nhận một danh sách phân tách bằng dấu phẩy, nên dev,mysql kích hoạt cả hai profile, và một danh sách YAML cũng cho kết quả tương tự. Dấu cách và dấu chấm phẩy không phải là ký tự phân tách, và cũng không được phép xuất hiện trong tên profile, vốn chỉ được chứa chữ cái, chữ số và một vài ký hiệu như -, _ hoặc dấu chấm.

### #443. Annotation nào thêm một tệp .properties tùy chỉnh vào Environment của Spring?
**Mức độ:** `Mid-level`

@PropertySource thêm một tệp .properties vào Environment, nhờ đó các key của nó có thể được đọc qua @Value hoặc Environment. Nó không thể tải tệp YAML. @ImportResource import các định nghĩa bean dạng XML, còn @ConfigurationProperties bind các key đã có sẵn trong Environment mà không tải tệp nào.

### #444. Một default profile tên dev đã được cấu hình. Điều gì xảy ra khi ứng dụng khởi động với --spring.profiles.active=prod?
**Mức độ:** `Mid-level`

Default profile chỉ được áp dụng khi không có profile nào đang hoạt động. Khi prod đã được thiết lập, từ dòng lệnh hay từ bất kỳ nguồn nào khác, dev bị bỏ qua hoàn toàn: các bean gắn @Profile("dev") không được tạo và application-dev.yml không được nạp. Để luôn thêm một profile, hãy dùng spring.profiles.include hoặc một profile group.

### #445. Làm thế nào để vô hiệu hóa một bean cho một profile cụ thể với @Profile?
**Mức độ:** `Mid-level`

Để vô hiệu hóa một bean cho một profile cụ thể, hãy dùng phép phủ định với dấu chấm than: @Profile("!production"). Điều này cho biết bean nên hoạt động với tất cả các profile NGOẠI TRỪ production. Cách này hữu ích để vô hiệu hóa các tính năng debug hoặc mock trong môi trường production.

### #446. Profile group trong Spring Boot 2.4+ là gì?
**Mức độ:** `Mid-level`

Một profile group đặt một tên logic cho một tập hợp các profile. Khai báo proddb và prodmq dưới dạng danh sách trong spring.profiles.group.production nghĩa là khi khởi động với --spring.profiles.active=production, các profile production, proddb và prodmq được kích hoạt cùng một lúc. Điều này giúp tránh lặp lại các danh sách profile dài ở mỗi lần triển khai.

### #447. Làm thế nào để kích hoạt một profile trong integration test của Spring Boot?
**Mức độ:** `Mid-level`

Annotation @ActiveProfiles kích hoạt các profile cụ thể trong quá trình chạy test (ví dụ: @ActiveProfiles("test")). Nó được dùng trên lớp test cùng với @SpringBootTest. Điều này cho phép sử dụng các cấu hình test (database H2, mock) mà không cần sửa code production.

### #448. Mối quan hệ giữa Environment và PropertyResolver trong Spring là gì?
**Mức độ:** `Mid-level`

Environment mở rộng PropertyResolver, kế thừa các phương thức của nó để phân giải thuộc tính (getProperty(), resolvePlaceholders()). PropertyResolver xử lý việc phân giải thuộc tính và placeholder, trong khi Environment bổ sung việc quản lý profile. Hệ thống phân cấp này cho phép truy cập thuộc tính thống nhất thông qua Environment, kết hợp việc phân giải cấu hình và phát hiện profile trong một giao diện duy nhất.

### #449. Làm thế nào để kích hoạt có điều kiện một cấu hình YAML cho một profile cụ thể?
**Mức độ:** `Mid-level`

Trong một tệp YAML, spring.config.activate.on-profile làm cho một phần chỉ hoạt động đối với một profile nhất định. Cách tiếp cận này tránh việc tạo nhiều tệp YAML riêng biệt cho các cấu hình đơn giản. Ví dụ, bạn có thể có các phần khác nhau trong application.yml được kích hoạt dựa trên profile.

### #450. Điều kiện nào chỉ đăng ký một bean khi feature.payments.enabled=true được thiết lập?
**Mức độ:** `Mid-level`

@ConditionalOnProperty kiểm tra một key trong Environment, ở đây với havingValue đặt là true, và matchIfMissing quyết định điều gì xảy ra khi key không tồn tại. @ConditionalOnResource kiểm tra một tệp, @ConditionalOnBean kiểm tra một bean đã tồn tại và @ConditionalOnClass kiểm tra một lớp trên classpath: không annotation nào trong số đó đọc giá trị cấu hình.

### #451. Làm thế nào để định nghĩa một profile mặc định nếu không có profile nào được kích hoạt rõ ràng?
**Mức độ:** `Mid-level`

Thuộc tính spring.profiles.default định nghĩa profile được sử dụng khi không có kích hoạt rõ ràng (ví dụ: spring.profiles.default: dev). Profile này bị bỏ qua nếu spring.profiles.active được thiết lập. Nó hữu ích để có hành vi nhất quán trong quá trình phát triển cục bộ mà không cần cấu hình bổ sung.

### #452. Spring Boot tải các tệp cấu hình cho profile theo thứ tự nào?
**Mức độ:** `Mid-level`

Spring Boot trước tiên tải application.yml (cấu hình cơ sở), sau đó tải application-{profile}.yml cho mỗi profile đang hoạt động. Các thuộc tính của tệp riêng theo profile sẽ ghi đè các thuộc tính của tệp cơ sở. Nếu nhiều profile cùng hoạt động, chúng được xử lý theo thứ tự kích hoạt, profile cuối cùng có độ ưu tiên cao nhất.

### #453. Làm thế nào để kết hợp nhiều profile với logic OR trong @Profile?
**Mức độ:** `Mid-level`

Để kích hoạt một bean nếu bất kỳ profile nào đang hoạt động (logic OR), hãy dùng một mảng hoặc phân tách bằng dấu pipe: @Profile({"dev", "test"}) hoặc @Profile("dev | test"). Bean sẽ được tải nếu dev HOẶC test đang hoạt động. Cách tiếp cận này cho phép chia sẻ cấu hình giữa nhiều môi trường.

### #454. Phương thức nào của interface Environment kiểm tra xem một profile có đang hoạt động hay không?
**Mức độ:** `Mid-level`

acceptsProfiles nhận một predicate Profiles được tạo bằng Profiles.of, vốn chấp nhận các biểu thức như prod hoặc !test. Nó trả về true khi các profile đang hoạt động, hoặc các profile mặc định nếu không có profile nào hoạt động, khớp với biểu thức. getDefaultProfiles chỉ liệt kê các profile dự phòng, containsProperty kiểm tra một key, còn setActiveProfiles thuộc về ConfigurableEnvironment.

### #455. Điều gì xảy ra nếu application-prod.yml chứa spring.profiles.active: metrics?
**Mức độ:** `Mid-level`

spring.profiles.active, default, include và group chỉ có thể được dùng trong các document không gắn với profile cụ thể. Tài liệu tham khảo đánh dấu chúng là không hợp lệ trong application-prod.yml và trong các document được kích hoạt bởi spring.config.activate.on-profile. Để kéo thêm các profile khác khi prod hoạt động, hãy khai báo một profile group trong application.yml.

### #456. Cách tổ chức profile nào dễ mở rộng nhất trong một ứng dụng Spring Boot đa môi trường?
**Mức độ:** `Mid-level`

Các profile nhỏ theo môi trường (dev, prod) và theo dịch vụ hạ tầng (mysql, redis), được kết hợp bằng profile group, giúp tránh trùng lặp thuộc tính: một nhóm production có thể kích hoạt prod, mysql và redis cùng lúc. Đặt thông tin đăng nhập trong tệp dùng chung hoặc rẽ nhánh code theo tên profile sẽ rải logic môi trường vào những nơi không phù hợp.
