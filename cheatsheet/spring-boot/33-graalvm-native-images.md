# 33. GraalVM Native Images

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#749** (`Senior`) — Tại sao một đối tượng lồng nhau trong lớp @ConfigurationProperties có thể không được bind trong native image?
- **#750** (`Senior`) — Một bean dùng @ConditionalOnProperty("feature.x.enabled"). Điều gì xảy ra trong một native image được tối ưu hóa bằng AOT?
- **#751** (`Senior`) — Sử dụng Maven plugin nào để build native image Spring Boot?
- **#752** (`Senior`) — Làm thế nào để phát hiện việc sử dụng reflection và tài nguyên mà Spring AOT không suy ra được?
- **#753** (`Senior`) — Nguyên tắc 'closed-world assumption' trong GraalVM Native Image là gì?
- **#754** (`Senior`) — Hạn chế chính nào ảnh hưởng đến việc sử dụng reflection trong một native image?
- **#755** (`Senior`) — Một service gọi trực tiếp RestClient và giải tuần tự hóa một DTO Order. Làm thế nào để Order có thể bind được trong native image?
- **#756** (`Senior`) — Sự khác biệt giữa build-time initialization và runtime initialization trong GraalVM là gì?
- **#757** (`Senior`) — Native image mang lại lợi thế chính nào cho các ứng dụng cloud native?
- **#758** (`Senior`) — Spring Boot 3 hỗ trợ việc tạo native image như thế nào?
- **#759** (`Senior`) — Lệnh nào cho phép kiểm thử một ứng dụng Spring Boot với xử lý AOT trên JVM?
- **#760** (`Senior`) — Công cụ nào cho phép tạo native image Spring Boot mà không cần cài đặt GraalVM cục bộ?
- **#761** (`Senior`) — Làm thế nào để kiểm tra trong một unit test thông thường rằng registrar tùy chỉnh có đóng góp các hints của nó?
- **#762** (`Senior`) — Làm thế nào để kiểm thử một ứng dụng native image bằng JUnit trong Spring Boot?
- **#763** (`Senior`) — Tại sao dynamic proxies cần hints đặc biệt trong GraalVM Native Image?
- **#764** (`Senior`) — Các CGLIB proxy, chẳng hạn proxy cho các lớp @Configuration, được xử lý thế nào trong native image?
- **#765** (`Senior`) — Một hạn chế quan trọng của việc tải tài nguyên trong native image là gì?
- **#766** (`Senior`) — Trong trường hợp nào thì native image KHÔNG được khuyến nghị?
- **#767** (`Senior`) — Goal Maven process-aot của Spring Boot hoạt động như thế nào?
- **#768** (`Senior`) — Interface nào của Spring Boot 3 cho phép đăng ký các hints tùy chỉnh cho native image?

---

## Câu hỏi & Câu trả lời nhanh

### #749. Tại sao một đối tượng lồng nhau trong lớp @ConfigurationProperties có thể không được bind trong native image?
**Mức độ:** `Senior`

Spring AOT tự động tạo reflection hints cho các configuration property, và các inner class được phát hiện. Một kiểu lồng nhau được khai báo ở nơi khác phải mang @NestedConfigurationProperty, nếu không nó sẽ không được phát hiện và không thể bind ở native. Với constructor binding thì annotation đặt trên trường, với record thì đặt trên tham số, và vẫn cần có các getter và setter public.

### #750. Một bean dùng @ConditionalOnProperty("feature.x.enabled"). Điều gì xảy ra trong một native image được tối ưu hóa bằng AOT?
**Mức độ:** `Senior`

Spring AOT đánh giá các annotation @Conditional dựa trên môi trường có mặt lúc build, và profile cũng dựa vào điều kiện. Các bean được tạo trong quá trình xử lý AOT luôn được tạo tại runtime và không thể tắt đi, vì vậy cần thiết lập các profile cần thiết trên execution process-aot. Các property không ảnh hưởng đến điều kiện vẫn hoạt động bình thường.

### #751. Sử dụng Maven plugin nào để build native image Spring Boot?
**Mức độ:** `Senior`

native-maven-plugin từ nhóm org.graalvm.buildtools là plugin chính thức để build native image với Maven. Spring Boot starter parent kích hoạt nó tự động trong profile 'native'. Chỉ cần khai báo plugin trong phần plugins và chạy mvn -Pnative spring-boot:build-image hoặc mvn -Pnative package tùy theo chế độ mong muốn.

### #752. Làm thế nào để phát hiện việc sử dụng reflection và tài nguyên mà Spring AOT không suy ra được?
**Mức độ:** `Senior`

Tracing agent của GraalVM, được gắn bằng -agentlib:native-image-agent kèm một thư mục đầu ra cho cấu hình, ghi lại việc sử dụng reflection, tài nguyên và proxy của các luồng mã được thực thi. Tài liệu của Spring Boot gắn nó vào jar đã qua xử lý AOT trên JVM; các tệp hint được ghi ra khi ứng dụng tắt có thể được xem lại và sao chép vào META-INF/native-image.

### #753. Nguyên tắc 'closed-world assumption' trong GraalVM Native Image là gì?
**Mức độ:** `Senior`

closed-world assumption có nghĩa là GraalVM phân tích tĩnh toàn bộ mã có thể truy cập tại build-time và giả định không có mã mới nào được nạp tại runtime. Bất kỳ thứ gì không được phát hiện trong quá trình phân tích đều bị loại khỏi binary cuối cùng. Điều này ngụ ý rằng các cơ chế động (reflection, proxies, nạp lớp) phải được khai báo rõ ràng thông qua hints để được đưa vào native executable.

### #754. Hạn chế chính nào ảnh hưởng đến việc sử dụng reflection trong một native image?
**Mức độ:** `Senior`

Phân tích tĩnh của GraalVM không phải lúc nào cũng thấy được những lớp, phương thức hoặc trường nào được truy cập qua reflection, nên nó bỏ qua metadata của chúng. Chúng phải được đăng ký thông qua hints, chẳng hạn @RegisterReflection hoặc các tệp JSON trong META-INF/native-image. Nếu thiếu, lời gọi reflection sẽ thất bại tại runtime dù nó vẫn hoạt động trên JVM.

### #755. Một service gọi trực tiếp RestClient và giải tuần tự hóa một DTO Order. Làm thế nào để Order có thể bind được trong native image?
**Mức độ:** `Senior`

@RegisterReflectionForBinding đăng ký constructor, trường, property và record component của các kiểu được chỉ định, những thứ mà việc serialization cần. Spring suy ra các hints này cho chữ ký của @RestController, nhưng không cho một DTO được đọc bằng RestClient bên trong thân phương thức. @Reflective chỉ được phát hiện trên bean trừ khi dùng @ReflectiveScan, và component scanning bỏ qua các lớp thông thường như Order.

### #756. Sự khác biệt giữa build-time initialization và runtime initialization trong GraalVM là gì?
**Mức độ:** `Senior`

Build-time initialization thực thi mã tĩnh và khởi tạo lớp trong quá trình native compilation, giảm thời gian khởi động. Runtime initialization trì hoãn việc thực thi cho đến khi khởi chạy native application. Theo mặc định, GraalVM khởi tạo các lớp tại build-time khi có thể, nhưng một số trường hợp (truy cập mạng, tệp tạm thời, thread) phải được khởi tạo tại runtime thông qua --initialize-at-run-time để tránh các trạng thái đóng băng không chính xác.

### #757. Native image mang lại lợi thế chính nào cho các ứng dụng cloud native?
**Mức độ:** `Senior`

Khởi động gần như tức thì là lợi thế chính cho cloud: các instance mới phục vụ traffic nhanh chóng, phù hợp với autoscaling theo chiều ngang và các nền tảng Function as a Service, nơi người dùng cảm nhận rõ cold start. Dung lượng bộ nhớ nhỏ hơn cũng cải thiện mật độ triển khai, dù mức cải thiện chính xác phụ thuộc vào ứng dụng và không phải là một con số cố định.

### #758. Spring Boot 3 hỗ trợ việc tạo native image như thế nào?
**Mức độ:** `Senior`

Spring Boot 3 tích hợp hỗ trợ native đầy đủ với xử lý AOT tự động, tạo ra các hints cần thiết (reflection, proxies, resources) cho hầu hết các Spring bean. spring-boot-maven-plugin bao gồm goal process-aot và profile native đã được cấu hình sẵn. Spring Boot 3 cũng đảm bảo các starter chính thức tương thích với native image, giảm đáng kể việc cấu hình thủ công cần thiết.

### #759. Lệnh nào cho phép kiểm thử một ứng dụng Spring Boot với xử lý AOT trên JVM?
**Mức độ:** `Senior`

Lệnh java -Dspring.aot.enabled=true -jar myapplication.jar cho phép kiểm thử xử lý AOT mà không cần biên dịch sang native image. Lệnh này kích hoạt mã AOT đã tạo trên một JVM thông thường, giúp nhanh chóng xác minh rằng ứng dụng hoạt động đúng với AOT trước khi biên dịch native (vốn tốn nhiều thời gian hơn). Điều này hữu ích để phát hiện sớm các vấn đề AOT trong chu kỳ phát triển.

### #760. Công cụ nào cho phép tạo native image Spring Boot mà không cần cài đặt GraalVM cục bộ?
**Mức độ:** `Senior`

Cloud Native Buildpacks chạy quá trình biên dịch native bên trong một builder container, với buildpack Paketo Java Native Image cung cấp GraalVM, nên ở máy cục bộ chỉ cần có Docker. Spring Boot điều khiển chúng bằng mvn -Pnative spring-boot:build-image, và image thu được không chứa JVM.

### #761. Làm thế nào để kiểm tra trong một unit test thông thường rằng registrar tùy chỉnh có đóng góp các hints của nó?
**Mức độ:** `Senior`

RuntimeHintsPredicates biến các hints mong đợi thành predicate: gọi registerHints trên một RuntimeHints mới, sau đó assert, ví dụ, rằng predicate tài nguyên chấp nhận các hints đó. Việc này chạy như một test JVM bình thường, nên một hint bị thiếu sẽ được phát hiện từ rất lâu trước một lần build native chậm chạp. RuntimeHints không phải là bean, nên @MockitoBean không áp dụng được.

### #762. Làm thế nào để kiểm thử một ứng dụng native image bằng JUnit trong Spring Boot?
**Mức độ:** `Senior`

Spring Boot cung cấp profile nativeTest để chạy các bài kiểm thử bên trong một native image thực sự. Lệnh mvn test -PnativeTest trước tiên biên dịch ứng dụng thành native image rồi chạy các bài kiểm thử bên trong nó. Điều này xác minh rằng mã thực sự hoạt động trong ngữ cảnh native (không có JVM). Nó chậm hơn các bài kiểm thử thông thường nhưng rất quan trọng để xác thực khả năng tương thích native trước khi triển khai.

### #763. Tại sao dynamic proxies cần hints đặc biệt trong GraalVM Native Image?
**Mức độ:** `Senior`

JDK dynamic proxy thường được định nghĩa tại runtime bởi Proxy.newProxyInstance cho một danh sách interface. Phân tích tĩnh không thể biết những tổ hợp interface nào sẽ được yêu cầu, và một native image không thể định nghĩa lớp mới tại runtime, nên mỗi tổ hợp phải được khai báo dưới dạng một proxy hint. Spring AOT đăng ký các hints này cho các JDK proxy mà nó cần.

### #764. Các CGLIB proxy, chẳng hạn proxy cho các lớp @Configuration, được xử lý thế nào trong native image?
**Mức độ:** `Senior`

Một native image không thể định nghĩa lớp mới tại runtime và không có cơ chế lazy class loading. Vì vậy Spring AOT tạo bytecode của các CGLIB proxy trong quá trình build, bên cạnh mã bean definition được sinh ra, nhờ đó ngữ nghĩa của @Configuration được giữ nguyên. Proxy hints chỉ áp dụng cho JDK interface proxy.

### #765. Một hạn chế quan trọng của việc tải tài nguyên trong native image là gì?
**Mức độ:** `Senior`

Tài nguyên (các tệp trong classpath) phải được khai báo rõ ràng thông qua resource hints để được đưa vào native image. GraalVM phân tích mã để phát hiện các mẫu phổ biến (getResource, getResourceAsStream) nhưng có thể bỏ sót một số trường hợp. Các tài nguyên không được khai báo sẽ gây ra lỗi tại runtime. Spring Boot 3 tự động tạo hints cho các tài nguyên Spring tiêu chuẩn (template, message, v.v.).

### #766. Trong trường hợp nào thì native image KHÔNG được khuyến nghị?
**Mức độ:** `Senior`

Đối với các ứng dụng yêu cầu tải động (dynamic loading) plugin hoặc mã một cách chuyên sâu tại runtime, native image không phù hợp do closed-world assumption. JIT của JVM truyền thống cũng tối ưu hóa tốt hơn các ứng dụng long-running với các mẫu thực thi phức tạp. Native image phù hợp hơn với microservices stateless, serverless và các ứng dụng yêu cầu khởi động nhanh với tải có thể dự đoán được.

### #767. Goal Maven process-aot của Spring Boot hoạt động như thế nào?
**Mức độ:** `Senior`

Goal process-aot phân tích ứng dụng Spring Boot, khởi động ngữ cảnh Spring ở chế độ giới hạn và tạo ra mã Java được tối ưu hóa cùng các hints cần thiết (reflection, proxies, resources) trong target/spring-aot. Mã được tạo sẵn này thay thế các cơ chế động thông thường của Spring, cho phép GraalVM biên dịch ứng dụng một cách chính xác. process-aot được thực thi tự động trước khi biên dịch native thông qua profile native.

### #768. Interface nào của Spring Boot 3 cho phép đăng ký các hints tùy chỉnh cho native image?
**Mức độ:** `Senior`

Interface RuntimeHintsRegistrar cho phép đăng ký các hints tùy chỉnh (reflection, resources, proxies, JNI, serialization) một cách lập trình. Bạn triển khai interface này và đăng ký nó qua @ImportRuntimeHints trên một lớp cấu hình. Phương thức registerHints() nhận một RuntimeHints, nơi bạn có thể khai báo chi tiết các thành phần cần thiết cho việc biên dịch native mà Spring không thể tự động phát hiện.
