# 31. Spring Cloud Config

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 19
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 19
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#700** (`Senior`) — Làm thế nào để Config Server kích hoạt refresh trên client ngay khi có commit mới trong repository Git?
- **#701** (`Senior`) — Phụ thuộc nào là bắt buộc để tạo một Config Server?
- **#702** (`Senior`) — Với backend Git, giá trị mặc định 0 của spring.cloud.config.server.git.refreshRate có nghĩa là gì?
- **#703** (`Senior`) — Backend cấu hình mặc định của Spring Cloud Config Server là gì?
- **#704** (`Senior`) — Theo mặc định, điều gì xảy ra khi Config Server khởi động với một Git URI không thể truy cập?
- **#705** (`Senior`) — Một client nên thêm dependency nào để sử dụng Config Server?
- **#706** (`Senior`) — Thiết lập nào khiến một client tải cấu hình từ Config Server khi khởi động?
- **#707** (`Senior`) — Vai trò của @RefreshScope trong một Config Client là gì?
- **#708** (`Senior`) — Làm thế nào để kích hoạt thủ công việc refresh cấu hình cho một client?
- **#709** (`Senior`) — Lợi ích chính của Spring Cloud Bus khi dùng với Config Server là gì?
- **#710** (`Senior`) — Làm thế nào để mã hóa một thuộc tính nhạy cảm trong Config Server?
- **#711** (`Senior`) — Thuộc tính nào định nghĩa khóa mã hóa đối xứng trong Config Server?
- **#712** (`Senior`) — Làm thế nào để bảo mật quyền truy cập Config Server bằng Basic Authentication?
- **#713** (`Senior`) — Config Server sử dụng mẫu URL nào để phục vụ các cấu hình?
- **#714** (`Senior`) — Làm thế nào để cấu hình nhiều repository Git trong Config Server?
- **#715** (`Senior`) — Ở chế độ import Config Data, làm thế nào để client dừng lại khi khởi động nếu không thể truy cập Config Server?
- **#716** (`Senior`) — Làm thế nào để cấu hình backend Vault thay vì Git trong Config Server?
- **#717** (`Senior`) — Config Server giải quyết các thuộc tính theo profile như thế nào?
- **#718** (`Senior`) — Lợi ích của việc tích hợp Config Server với Eureka (service discovery) là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #700. Làm thế nào để Config Server kích hoạt refresh trên client ngay khi có commit mới trong repository Git?
**Mức độ:** `Senior`

Thư viện spring-cloud-config-monitor kích hoạt endpoint /monitor mà các nhà cung cấp Git gọi tới thông qua webhook. Config Server xác định những ứng dụng nào có thể bị ảnh hưởng bởi commit và gửi cho chúng một sự kiện refresh, thường qua Spring Cloud Bus. refreshRate chỉ kiểm soát tần suất server fetch, còn @RefreshScope không bao giờ poll.

### #701. Phụ thuộc nào là bắt buộc để tạo một Config Server?
**Mức độ:** `Senior`

Config Server được phân phối dưới dạng artifact spring-cloud-config-server, được thêm vào một ứng dụng Spring Boot có annotation @EnableConfigServer. Không artifact nào trong ba artifact còn lại chứa server, nên không cái nào có thể biến một ứng dụng thành Config Server. Starter bootstrap chỉ kích hoạt lại bootstrap context cũ.

### #702. Với backend Git, giá trị mặc định 0 của spring.cloud.config.server.git.refreshRate có nghĩa là gì?
**Mức độ:** `Senior`

refreshRate được tính bằng giây và mặc định là 0, nghĩa là Config Server fetch từ repository Git mỗi khi một client yêu cầu cấu hình. Một giá trị dương sẽ dùng lại bản sao cục bộ trong khoảng thời gian đó, còn một giá trị âm sẽ vô hiệu hóa việc fetch. Thuộc tính này chỉ tác động đến server: client vẫn cần refresh để nhận các giá trị mới.

### #703. Backend cấu hình mặc định của Spring Cloud Config Server là gì?
**Mức độ:** `Senior`

Git là backend mặc định của Spring Cloud Config Server. Nó sử dụng một repository Git để lưu trữ các tệp cấu hình, cung cấp khả năng quản lý phiên bản tự động, lịch sử thay đổi đầy đủ và khả năng rollback. Máy chủ clone repository về cục bộ và cung cấp các cấu hình dựa trên branch/tag được yêu cầu. Các backend khác như filesystem, Vault hoặc JDBC cũng có sẵn nhưng yêu cầu cấu hình rõ ràng.

### #704. Theo mặc định, điều gì xảy ra khi Config Server khởi động với một Git URI không thể truy cập?
**Mức độ:** `Senior`

Config Server clone repository Git theo kiểu lazy, ở yêu cầu đầu tiên, nên một URI sai hoặc không truy cập được không ngăn nó khởi động. Đặt spring.cloud.config.server.git.cloneOnStart=true khiến nó clone ngay trong quá trình khởi động và fail fast, giúp phát hiện các vấn đề của repository trước khi có client nào phụ thuộc vào server.

### #705. Một client nên thêm dependency nào để sử dụng Config Server?
**Mức độ:** `Senior`

spring-cloud-starter-config mang theo Config Client, thành phần tích hợp vào Config Data API của Spring Boot để tải các thuộc tính từ xa khi khởi động. Bootstrap context cũ chỉ được dùng khi có spring-cloud-starter-bootstrap hoặc spring.cloud.bootstrap.enabled=true. Để expose endpoint refresh nhằm tải lại giá trị lúc runtime thì cũng cần thêm Actuator.

### #706. Thiết lập nào khiến một client tải cấu hình từ Config Server khi khởi động?
**Mức độ:** `Senior`

Kể từ Spring Boot 2.4, client khai báo server thông qua Config Data API bằng một import configserver:, hoặc ghi URL trực tiếp, hoặc để trống để dùng spring.cloud.config.uri, có giá trị mặc định là localhost:8888. Thuộc tính git.uri thuộc về server, còn spring.config.location không lấy gì từ Config Server.

### #707. Vai trò của @RefreshScope trong một Config Client là gì?
**Mức độ:** `Senior`

@RefreshScope cho phép một bean tải lại các thuộc tính được inject qua @Value mà không cần khởi động lại ứng dụng. Khi một refresh được kích hoạt (qua /actuator/refresh), Spring hủy và tạo lại các bean được chú thích bằng @RefreshScope, cho phép chúng lấy giá trị mới từ Config Server. Điều này rất cần thiết cho cấu hình động mà không gây gián đoạn.

### #708. Làm thế nào để kích hoạt thủ công việc refresh cấu hình cho một client?
**Mức độ:** `Senior`

Một POST đến /actuator/refresh khiến client tải lại cấu hình từ xa, bind lại các bean @ConfigurationProperties và xóa refresh scope để các bean @RefreshScope được tạo lại ở lần sử dụng tiếp theo. Endpoint này phải được expose qua Actuator và trả về các key đã thay đổi. configprops chỉ hiển thị các binding hiện tại.

### #709. Lợi ích chính của Spring Cloud Bus khi dùng với Config Server là gì?
**Mức độ:** `Senior`

Spring Cloud Bus liên kết các instance thông qua một message broker như RabbitMQ hoặc Kafka. Thay vì gọi /actuator/refresh trên từng instance, một lệnh gọi duy nhất đến /actuator/busrefresh trên bất kỳ instance nào sẽ phát đi một sự kiện refresh và mọi instance đều tải lại cấu hình, nên không ai phải theo dõi và gọi từng instance.

### #710. Làm thế nào để mã hóa một thuộc tính nhạy cảm trong Config Server?
**Mức độ:** `Senior`

Việc thêm tiền tố {cipher} vào giá trị cho Config Server biết rằng giá trị đó đã được mã hóa. Server sẽ tự động giải mã giá trị trước khi truyền đến client. Việc mã hóa được thực hiện thông qua endpoint /encrypt của Config Server, sử dụng khóa đối xứng hoặc bất đối xứng (RSA). Điều này cho phép lưu trữ secret trong Git mà không có nguy cơ bị lộ.

### #711. Thuộc tính nào định nghĩa khóa mã hóa đối xứng trong Config Server?
**Mức độ:** `Senior`

encrypt.key định nghĩa khóa mã hóa đối xứng được Config Server sử dụng để mã hóa/giải mã các thuộc tính. Khóa này phải được giữ bí mật và không bao giờ được commit vào Git. Để tăng cường bảo mật trong môi trường production, nên dùng khóa bất đối xứng RSA (encrypt.keyStore.*), cho phép tách biệt việc mã hóa (khóa công khai) và giải mã (khóa riêng tư).

### #712. Làm thế nào để bảo mật quyền truy cập Config Server bằng Basic Authentication?
**Mức độ:** `Senior`

Việc thêm spring-boot-starter-security vào Config Server sẽ tự động kích hoạt xác thực HTTP Basic. Sau đó, định nghĩa spring.security.user.name và spring.security.user.password. Ở phía client, chỉ định thông tin xác thực qua spring.cloud.config.username và spring.cloud.config.password. Để tăng cường bảo mật trong môi trường production, hãy dùng OAuth2 hoặc mTLS.

### #713. Config Server sử dụng mẫu URL nào để phục vụ các cấu hình?
**Mức độ:** `Senior`

Mẫu /{application}/{profile}/{label} cung cấp quyền truy cập vào các cấu hình. {application} khớp với spring.application.name của client, {profile} là profile đang hoạt động (dev, prod), và {label} là branch/tag Git (mặc định master/main). Ví dụ: /myapp/dev/main trả về các cấu hình myapp cho profile dev từ branch main. Còn có các mẫu khác như /{application}-{profile}.yml.

### #714. Làm thế nào để cấu hình nhiều repository Git trong Config Server?
**Mức độ:** `Senior`

Việc sử dụng spring.cloud.config.server.git.repos với một pattern cho phép định tuyến các ứng dụng đến những repository khác nhau. Ví dụ, định nghĩa một repo cho app1 và app2, một repo khác cho app3. Điều này cho phép tách biệt các cấu hình theo nhóm, lĩnh vực nghiệp vụ hoặc cấp độ bảo mật. Mỗi repository có thể có credentials và branch mặc định riêng.

### #715. Ở chế độ import Config Data, làm thế nào để client dừng lại khi khởi động nếu không thể truy cập Config Server?
**Mức độ:** `Senior`

Khi không có tiền tố optional:, client coi Config Server là bắt buộc và không khởi động được nếu không thể kết nối, đúng như những gì fail-fast làm với bootstrap cũ. Với optional:, client lặng lẽ khởi động bằng các thuộc tính cục bộ, một rủi ro trong môi trường production. Retry cũng cần spring.cloud.config.fail-fast và spring.cloud.config.retry.enabled.

### #716. Làm thế nào để cấu hình backend Vault thay vì Git trong Config Server?
**Mức độ:** `Senior`

Backend Vault được kích hoạt bằng cách chạy Config Server với profile vault và thiết lập các thuộc tính spring.cloud.config.server.vault.* như host, port, backend và xác thực. Theo mặc định, mỗi client truyền Vault token của mình trong header X-Config-Token, nên các quy tắc truy cập của Vault vẫn được áp dụng cho từng client. Không có annotation riêng nào cho việc này.

### #717. Config Server giải quyết các thuộc tính theo profile như thế nào?
**Mức độ:** `Senior`

Config Server hợp nhất các file application.yml và application-{profile}.yml theo thứ tự ưu tiên: thuộc tính riêng của profile > thuộc tính chung. Ví dụ, với profile dev, application-dev.yml ghi đè application.yml. Client nhận được kết quả đã hợp nhất. Nhiều profile có thể hoạt động đồng thời, tạo thành một chuỗi giải quyết (application.yml < application-profile1.yml < application-profile2.yml).

### #718. Lợi ích của việc tích hợp Config Server với Eureka (service discovery) là gì?
**Mức độ:** `Senior`

Việc tích hợp với Eureka cho phép client tự động khám phá Config Server thông qua tên dịch vụ của nó thay vì một URL được hardcode. Cấu hình spring.cloud.config.discovery.enabled=true và spring.cloud.config.discovery.serviceId=config-server sẽ kích hoạt tính năng này. Điều này mang lại khả năng phục hồi (load balancing giữa các instance), tính linh hoạt (không có URL tĩnh) và tạo điều kiện thuận lợi cho việc triển khai đa môi trường.
