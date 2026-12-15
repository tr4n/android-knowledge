# 29. Spring Boot và Docker

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 19
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 19
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#656** (`Senior`) — Layered JAR trong Spring Boot là gì?
- **#657** (`Senior`) — Vai trò của Spring Boot Buildpacks là gì?
- **#658** (`Senior`) — Tại sao Dockerfile của Spring Boot nên dùng ENTRYPOINT dạng exec ["java", "-jar", "app.jar"]?
- **#659** (`Senior`) — Module spring-boot-docker-compose làm gì khi ứng dụng khởi động ở môi trường local?
- **#660** (`Senior`) — Nên ưu tiên base image nào cho một container Spring Boot trong môi trường production?
- **#661** (`Senior`) — Trên Java 25, Spring Boot khuyến nghị cách nào để giảm thời gian khởi động JVM trong container?
- **#662** (`Senior`) — Lợi ích chính của multi-stage build đối với Spring Boot là gì?
- **#663** (`Senior`) — Làm thế nào để trích xuất các lớp từ một layered JAR trong Dockerfile?
- **#664** (`Senior`) — Tại sao nên dùng ENTRYPOINT thay vì CMD trong Dockerfile của Spring Boot?
- **#665** (`Senior`) — Làm thế nào để cấu hình health check cho Spring Boot trong Docker Compose?
- **#666** (`Senior`) — Sự khác biệt giữa volumes và bind mounts trong Docker Compose là gì?
- **#667** (`Senior`) — Làm thế nào để định nghĩa các phụ thuộc giữa các service trong Docker Compose?
- **#668** (`Senior`) — Nên ưu tiên tùy chọn JVM nào cho một container có bộ nhớ giới hạn?
- **#669** (`Senior`) — Tại sao nên dùng người dùng không phải root trong một container Spring Boot?
- **#670** (`Senior`) — Làm thế nào để truyền các Spring profile đang hoạt động qua Docker Compose?
- **#671** (`Senior`) — Lợi ích chính của image distroless đối với Spring Boot là gì?
- **#672** (`Senior`) — Làm thế nào để tối ưu hóa việc build lại Docker với cache Maven/Gradle?
- **#673** (`Senior`) — Thiết lập garbage collector nào là lựa chọn mặc định hợp lý cho một web service Spring Boot điển hình trong container?
- **#674** (`Senior`) — Điều gì phân biệt restart: unless-stopped với restart: always trong Docker Compose?

---

## Câu hỏi & Câu trả lời nhanh

### #656. Layered JAR trong Spring Boot là gì?
**Mức độ:** `Senior`

Layered JAR nhóm nội dung của nó thành các lớp (dependencies, spring-boot-loader, snapshot-dependencies, application) được liệt kê trong một layers index. Sau khi trích xuất, mỗi lớp trở thành một lớp Docker riêng, nên khi thay đổi mã chỉ có lớp application nhỏ được build lại và push, trong khi lớp dependency lớn và hiếm khi thay đổi vẫn nằm trong cache.

### #657. Vai trò của Spring Boot Buildpacks là gì?
**Mức độ:** `Senior`

Buildpacks tự động tạo các image Docker được tối ưu mà không cần Dockerfile. Chúng phát hiện loại ứng dụng, cài đặt runtime phù hợp, cấu hình các tối ưu hóa JVM và áp dụng các thực hành bảo mật tốt nhất. Cách tiếp cận này loại bỏ việc bảo trì Dockerfile thủ công và đảm bảo các image tuân thủ tiêu chuẩn ngành.

### #658. Tại sao Dockerfile của Spring Boot nên dùng ENTRYPOINT dạng exec ["java", "-jar", "app.jar"]?
**Mức độ:** `Senior`

Với dạng shell, Docker khởi động /bin/sh -c, tiến trình này trở thành PID 1 và không chuyển tiếp SIGTERM tới JVM. Khi đó docker stop chờ hết timeout rồi kill tiến trình, nên graceful shutdown của Spring Boot, được bật mặc định từ 3.4, không bao giờ chạy. Dạng exec biến java thành PID 1, nhưng không mở rộng các biến như $JAVA_OPTS.

### #659. Module spring-boot-docker-compose làm gì khi ứng dụng khởi động ở môi trường local?
**Mức độ:** `Senior`

Module này tìm compose.yml trong thư mục làm việc, chạy docker compose up và tạo các bean ConnectionDetails cho những image được nhận diện như Postgres, Redis hoặc RabbitMQ, dùng các port host đã được ánh xạ. Các bean này được ưu tiên hơn các thuộc tính kết nối spring.*. Module chạy docker compose stop khi ứng dụng tắt và mặc định bị bỏ qua trong test.

### #660. Nên ưu tiên base image nào cho một container Spring Boot trong môi trường production?
**Mức độ:** `Senior`

Nên sử dụng một image Java LTS JRE tối giản, được duy trì và an toàn (như eclipse-temurin:<version>-jre). Loại image này giảm bề mặt tấn công, kích thước cuối cùng và được hưởng lợi từ các bản cập nhật thường xuyên. Image distroless có thể mang lại mức bảo mật cao hơn nữa nhưng làm việc gỡ lỗi phức tạp hơn.

### #661. Trên Java 25, Spring Boot khuyến nghị cách nào để giảm thời gian khởi động JVM trong container?
**Mức độ:** `Senior`

Từ Java 25, tài liệu Spring Boot khuyến nghị dùng AOT cache của JVM, phiên bản kế nhiệm của CDS. Một lần chạy huấn luyện với -XX:AOTCacheOutput=app.aot và -Dspring.context.exit=onRefresh sẽ tạo tệp cache, sau đó -XX:AOTCache=app.aot tái sử dụng nó khi khởi động. Cách này chỉ hoạt động với ứng dụng đã được trích xuất, không phải uber jar, và layertools đã bị loại bỏ kể từ 4.1.

### #662. Lợi ích chính của multi-stage build đối với Spring Boot là gì?
**Mức độ:** `Senior`

Multi-stage build biên dịch trong một stage đầu tiên chứa JDK và Maven hoặc Gradle, rồi chỉ sao chép jar hoặc các lớp đã trích xuất của nó sang stage cuối dựa trên JRE. Công cụ build, mã nguồn và local repository không bao giờ có mặt trong image runtime, giúp image nhỏ hơn và loại bỏ những công cụ mà kẻ tấn công có thể lợi dụng.

### #663. Làm thế nào để trích xuất các lớp từ một layered JAR trong Dockerfile?
**Mức độ:** `Senior`

Kể từ Spring Boot 3.3, jar mode tools thay thế layertools, vốn đã bị loại bỏ trong 4.1. extract --layers đọc layers index và ghi dependencies, spring-boot-loader, snapshot-dependencies và application vào các thư mục riêng, nhờ đó mỗi thư mục được sao chép thành một lớp Docker riêng. list-layers chỉ in ra tên các lớp.

### #664. Tại sao nên dùng ENTRYPOINT thay vì CMD trong Dockerfile của Spring Boot?
**Mức độ:** `Senior`

ENTRYPOINT cố định tệp thực thi, ví dụ java -jar app.jar, trong khi CMD cung cấp các đối số mặc định sẽ bị thay thế bởi các đối số của docker run. Các đối số này được nối vào sau jar, nên chúng được truyền tới Spring Boot, chẳng hạn --spring.profiles.active=prod, chứ không tới JVM. Các tùy chọn JVM có thể được truyền qua biến môi trường JDK_JAVA_OPTIONS.

### #665. Làm thế nào để cấu hình health check cho Spring Boot trong Docker Compose?
**Mức độ:** `Senior`

Khóa healthcheck chạy một lệnh bên trong container, chẳng hạn curl -f http://localhost:8080/actuator/health || exit 1, theo interval và timeout đã đặt. Docker sau đó đánh dấu container là healthy hoặc unhealthy. Docker không tự khởi động lại một container unhealthy, và các image tối giản hoặc distroless có thể không có curl.

### #666. Sự khác biệt giữa volumes và bind mounts trong Docker Compose là gì?
**Mức độ:** `Senior`

Volumes được Docker quản lý tại một vị trí hệ thống chuyên dụng và tồn tại sau khi container bị xóa. Bind mounts liên kết một đường dẫn host cụ thể với container, hữu ích cho phát triển nhưng kém di động hơn. Đối với Spring Boot trong production, hãy ưu tiên volumes cho log và dữ liệu bền vững vì chúng mang lại hiệu năng và sự cô lập tốt hơn.

### #667. Làm thế nào để định nghĩa các phụ thuộc giữa các service trong Docker Compose?
**Mức độ:** `Senior`

Khóa depends_on xác định thứ tự khởi động của các service nhưng không đảm bảo service được phụ thuộc đã sẵn sàng. Đối với Spring Boot đang chờ PostgreSQL, việc thêm condition: service_healthy cùng với một healthcheck trên cơ sở dữ liệu đảm bảo ứng dụng chỉ khởi động khi DB chấp nhận kết nối. Điều này tránh các lỗi kết nối khi khởi động.

### #668. Nên ưu tiên tùy chọn JVM nào cho một container có bộ nhớ giới hạn?
**Mức độ:** `Senior`

Hỗ trợ container được bật mặc định, nên JVM đọc được giới hạn bộ nhớ của container, nhưng mặc định chỉ dành cho heap 25 phần trăm của giới hạn đó. MaxRAMPercentage=75.0 cho phép heap dùng phần lớn giới hạn mà vẫn chừa chỗ cho metaspace, stack của các thread và direct buffer, vốn cũng được tính vào giới hạn và có thể gây ra OOM kill.

### #669. Tại sao nên dùng người dùng không phải root trong một container Spring Boot?
**Mức độ:** `Senior`

Nếu kẻ tấn công khai thác được ứng dụng, một tiến trình chạy với quyền root sẽ trao cho chúng quyền root bên trong container và khiến mọi vụ thoát khỏi container (container escape) gây thiệt hại nặng hơn. Tạo một người dùng riêng và chuyển sang người dùng đó bằng USER là áp dụng nguyên tắc đặc quyền tối thiểu. Kubernetes cũng có thể đặt một user ID không phải root bằng runAsUser trong security context của pod.

### #670. Làm thế nào để truyền các Spring profile đang hoạt động qua Docker Compose?
**Mức độ:** `Senior`

Spring Boot ánh xạ biến môi trường SPRING_PROFILES_ACTIVE sang spring.profiles.active thông qua relaxed binding, nên cùng một image có thể chạy ở chế độ prod mà không cần build lại. Các tệp profile như application-prod.yml sau đó được nạp chồng lên application.yml. Nhiều profile được phân tách bằng dấu phẩy, như prod,monitoring.

### #671. Lợi ích chính của image distroless đối với Spring Boot là gì?
**Mức độ:** `Senior`

Image distroless chỉ chứa runtime và các thư viện của nó, không có shell, trình quản lý gói hay tiện ích hệ thống, nên có ít gói cần vá hơn và ít công cụ hơn cho kẻ tấn công. Đánh đổi nằm ở việc debug: không thể docker exec vào shell, không có curl cho healthcheck của Docker, nên phải dựa vào debug container hoặc remote debugging JVM.

### #672. Làm thế nào để tối ưu hóa việc build lại Docker với cache Maven/Gradle?
**Mức độ:** `Senior`

Docker tái sử dụng một lớp miễn là đầu vào của nó không thay đổi. Chỉ sao chép pom.xml, chạy mvn dependency:go-offline, rồi mới sao chép src giúp lớp dependency được giữ trong cache cho đến khi pom thay đổi. Sao chép mọi thứ trước sẽ làm lớp này mất hiệu lực sau mỗi lần sửa mã. Một cache mount của BuildKit trên ~/.m2 là lựa chọn bổ sung.

### #673. Thiết lập garbage collector nào là lựa chọn mặc định hợp lý cho một web service Spring Boot điển hình trong container?
**Mức độ:** `Senior`

G1 là collector mặc định của JVM trên các máy thuộc lớp server, nhắm tới một mục tiêu thời gian dừng trong khi vẫn giữ throughput cao. Việc đặt nó một cách tường minh có ý nghĩa trong các container nhỏ: khi có ít hơn hai CPUs hoặc dưới 1792 MB bộ nhớ, cơ chế ergonomics sẽ chọn Serial GC thay thế. Cờ CMS đã lỗi thời và bị bỏ qua, ZGC là tùy chọn, còn Serial GC chỉ dùng một thread.

### #674. Điều gì phân biệt restart: unless-stopped với restart: always trong Docker Compose?
**Mức độ:** `Senior`

Cả hai chính sách đều khởi động lại container mỗi khi nó thoát, kể cả trong vòng lặp crash. Điểm khác biệt là việc dừng thủ công: với always, container sẽ chạy lại khi Docker daemon khởi động lại; với unless-stopped, nó vẫn ở trạng thái dừng. Giới hạn số lần thử thuộc về on-failure:N, và không chính sách nào phản ứng với một healthcheck unhealthy.
