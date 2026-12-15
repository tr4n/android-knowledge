# 22. Async và Scheduling

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#481** (`Mid-level`) — Annotation nào làm cho một method trở nên bất đồng bộ trong Spring?
- **#482** (`Mid-level`) — Annotation nào kích hoạt hỗ trợ cho các method @Async trong Spring?
- **#483** (`Mid-level`) — Kiểu trả về legacy nào cho phép lấy kết quả của một method @Async?
- **#484** (`Mid-level`) — Lợi thế chính của CompletableFuture so với Future đối với các method @Async là gì?
- **#485** (`Mid-level`) — Trong các phiên bản Spring hiện nay, một method @Async nên trả về một giá trị đã được tính toán sẵn như thế nào?
- **#486** (`Mid-level`) — Trong một ứng dụng Spring Boot, annotation nào chạy định kỳ một phương thức của bean?
- **#487** (`Mid-level`) — Làm thế nào để bật hỗ trợ cho các tác vụ theo lịch với @Scheduled?
- **#488** (`Mid-level`) — Biểu thức cron '0 0 2 * * ?' trong @Scheduled có nghĩa là gì?
- **#489** (`Mid-level`) — Sự khác biệt giữa fixedRate và fixedDelay trong @Scheduled là gì?
- **#490** (`Mid-level`) — Tham số initialDelay trong @Scheduled dùng để làm gì?
- **#491** (`Mid-level`) — Interface Spring nào đại diện cho một trình thực thi tác vụ bất đồng bộ?
- **#492** (`Mid-level`) — Triển khai TaskExecutor nào sử dụng thread pool có thể tái sử dụng cho @Async?
- **#493** (`Mid-level`) — Tại sao việc gọi trực tiếp một phương thức @Async từ cùng một class lại không hoạt động?
- **#494** (`Mid-level`) — Làm thế nào để xử lý các exception không được bắt trong các phương thức @Async trả về void?
- **#495** (`Mid-level`) — Điều gì xảy ra nếu một phương thức @Scheduled ném ra một exception không được bắt?
- **#496** (`Mid-level`) — Làm thế nào để cấu hình một TaskExecutor tùy chỉnh cho các phương thức @Async?
- **#497** (`Mid-level`) — Làm thế nào để dùng các TaskExecutor khác nhau cho các phương thức @Async khác nhau?
- **#498** (`Mid-level`) — Thuộc tính nào của ThreadPoolTaskExecutor thiết lập số lượng thread cơ sở mà pool luôn giữ lại?
- **#499** (`Mid-level`) — Làm thế nào để chỉ định múi giờ cho một biểu thức cron trong @Scheduled?
- **#500** (`Mid-level`) — Một biểu thức cron của Spring (định dạng chuẩn) chứa bao nhiêu trường?
- **#501** (`Mid-level`) — Làm thế nào để thực thi nhiều tác vụ @Scheduled song song?
- **#502** (`Mid-level`) — Những kiểu trả về nào được phép cho một phương thức @Async?
- **#503** (`Mid-level`) — Endpoint Actuator nào cho phép liệt kê các tác vụ đã lên lịch đang hoạt động?
- **#504** (`Mid-level`) — Với corePoolSize=4, maxPoolSize=16 và queueCapacity=100, khi nào ThreadPoolTaskExecutor tạo thread thứ năm?
- **#505** (`Mid-level`) — Làm thế nào để cấu hình sử dụng virtual threads (Java 21+) cho các tác vụ @Async trong Spring Boot 3.2+?

---

## Câu hỏi & Câu trả lời nhanh

### #481. Annotation nào làm cho một method trở nên bất đồng bộ trong Spring?
**Mức độ:** `Mid-level`

@Async đánh dấu một method để thực thi bất đồng bộ: Spring đánh chặn lời gọi thông qua một proxy và giao công việc cho một TaskExecutor, nên phía gọi trả về ngay lập tức. Phù hợp với các thao tác dài như gửi email hay xử lý file. Còn @Scheduled thì kích hoạt method theo bộ hẹn giờ, và cả @Transactional lẫn @Background đều không chuyển công việc sang thread khác.

### #482. Annotation nào kích hoạt hỗ trợ cho các method @Async trong Spring?
**Mức độ:** `Mid-level`

@EnableAsync kích hoạt việc xử lý các annotation @Async. Nó phải được đặt trên một lớp @Configuration. Nếu không có annotation này, @Async sẽ bị bỏ qua và các method thực thi đồng bộ.

### #483. Kiểu trả về legacy nào cho phép lấy kết quả của một method @Async?
**Mức độ:** `Mid-level`

Future<T> là kiểu trả về truyền thống cho một method @Async: Spring trả nó về ngay lập tức và phía gọi lấy kết quả sau bằng get(), lời gọi này chặn cho đến khi tác vụ kết thúc hoặc ném ExecutionException nếu tác vụ thất bại. Promise không phải là một kiểu Java, và Observable thuộc về RxJava, không thuộc hợp đồng @Async.

### #484. Lợi thế chính của CompletableFuture so với Future đối với các method @Async là gì?
**Mức độ:** `Mid-level`

CompletableFuture cho phép kết hợp theo phong cách hàm (thenApply, thenCompose, thenCombine) và các callback không chặn. Future yêu cầu lời gọi chặn .get() để lấy kết quả. CompletableFuture cũng cung cấp xử lý lỗi qua exceptionally() và whenComplete().

### #485. Trong các phiên bản Spring hiện nay, một method @Async nên trả về một giá trị đã được tính toán sẵn như thế nào?
**Mức độ:** `Mid-level`

AsyncResult đã bị deprecated từ Spring Framework 6.0 để nhường chỗ cho CompletableFuture, và ListenableFuture đã bị loại bỏ trong Spring Framework 7. CompletableFuture.completedFuture(value) trả cho phía gọi một future đã hoàn tất mà họ có thể kết hợp tiếp. Spring không bao giờ bọc một giá trị thuần: method @Async trả về kết quả phải khai báo một kiểu Future.

### #486. Trong một ứng dụng Spring Boot, annotation nào chạy định kỳ một phương thức của bean?
**Mức độ:** `Mid-level`

@Scheduled đánh dấu một phương thức để thực thi định kỳ thông qua fixedRate, fixedDelay hoặc cron, kèm initialDelay tùy chọn. Phương thức không được nhận tham số và phải trả về void (trừ các phương thức trả về Publisher reactive). @Retryable chỉ lặp lại một lời gọi đã thất bại, @Schedule của Jakarta EE thuộc về EJB timer service, và TimerTask được chạy bởi java.util.Timer, không phải bởi Spring.

### #487. Làm thế nào để bật hỗ trợ cho các tác vụ theo lịch với @Scheduled?
**Mức độ:** `Mid-level`

@EnableScheduling kích hoạt việc xử lý các annotation @Scheduled. Phải được đặt trên một lớp @Configuration. Tự động tạo một TaskScheduler mặc định với một thread duy nhất (có thể cấu hình).

### #488. Biểu thức cron '0 0 2 * * ?' trong @Scheduled có nghĩa là gì?
**Mức độ:** `Mid-level`

Biểu thức cron '0 0 2 * * ?' có nghĩa là thực thi vào lúc 2 giờ sáng mỗi ngày. Định dạng Spring: giây phút giờ ngày tháng thứ-trong-tuần. '?' có nghĩa là 'không có giá trị cụ thể' cho thứ trong tuần.

### #489. Sự khác biệt giữa fixedRate và fixedDelay trong @Scheduled là gì?
**Mức độ:** `Mid-level`

fixedRate đo chu kỳ giữa các thời điểm bắt đầu của những lần chạy liên tiếp, còn fixedDelay đo từ lúc kết thúc một lần chạy đến lúc bắt đầu lần kế tiếp. Với ThreadPoolTaskScheduler mặc định, một lần chạy fixed-rate bị quá giờ sẽ khiến lần tiếp theo bắt đầu trễ chứ không chạy chồng lên nhau. Cả hai giá trị đều tính bằng mili giây trừ khi timeUnit chỉ định khác.

### #490. Tham số initialDelay trong @Scheduled dùng để làm gì?
**Mức độ:** `Mid-level`

initialDelay xác định độ trễ trước lần thực thi đầu tiên (tính bằng mili giây). Hữu ích để trì hoãn việc bắt đầu một tác vụ theo lịch khi ứng dụng khởi động. Hoạt động với fixedRate và fixedDelay, nhưng không hoạt động với cron.

### #491. Interface Spring nào đại diện cho một trình thực thi tác vụ bất đồng bộ?
**Mức độ:** `Mid-level`

TaskExecutor là lớp trừu tượng của Spring cho việc thực thi tác vụ bất đồng bộ. Kế thừa java.util.concurrent.Executor. Các triển khai phổ biến: SimpleAsyncTaskExecutor, ThreadPoolTaskExecutor, ConcurrentTaskExecutor. Cho phép cấu hình thread pool cho @Async.

### #492. Triển khai TaskExecutor nào sử dụng thread pool có thể tái sử dụng cho @Async?
**Mức độ:** `Mid-level`

ThreadPoolTaskExecutor bao bọc một java.util.concurrent.ThreadPoolExecutor và tái sử dụng các thread của nó, với corePoolSize, maxPoolSize và queueCapacity để giới hạn tính đồng thời. SimpleAsyncTaskExecutor khởi tạo một thread mới cho mỗi tác vụ, còn ConcurrentTaskExecutor chỉ đóng vai trò adapter cho một Executor có sẵn. Khi bật thread ảo, Spring Boot cố ý dùng một executor không có pool thay thế.

### #493. Tại sao việc gọi trực tiếp một phương thức @Async từ cùng một class lại không hoạt động?
**Mức độ:** `Mid-level`

@Async dựa vào proxy AOP của Spring. Một lời gọi nội bộ (this.methodAsync()) bỏ qua proxy và thực thi đồng bộ. Proxy chỉ chặn các lời gọi từ bên ngoài. Giải pháp: inject chính bean đó qua ApplicationContext, tách phương thức sang một @Component khác, hoặc dùng AspectJ weaving. Thực hành tốt nhất: luôn tách logic bất đồng bộ vào một service riêng.

### #494. Làm thế nào để xử lý các exception không được bắt trong các phương thức @Async trả về void?
**Mức độ:** `Mid-level`

Triển khai AsyncConfigurer và ghi đè getAsyncUncaughtExceptionHandler() để trả về một handler tùy chỉnh. Handler này nhận tất cả các exception từ các phương thức @Async void. Đối với các phương thức dùng Future/CompletableFuture, exception được bao bọc trong Future.

### #495. Điều gì xảy ra nếu một phương thức @Scheduled ném ra một exception không được bắt?
**Mức độ:** `Mid-level`

Exception được ghi log nhưng các lần thực thi tiếp theo vẫn tiếp tục bình thường. Exception không lan truyền và không dừng scheduler. Thực hành tốt nhất: bao bọc code trong try-catch hoặc dùng SchedulingConfigurer với TaskScheduler tùy chỉnh.

### #496. Làm thế nào để cấu hình một TaskExecutor tùy chỉnh cho các phương thức @Async?
**Mức độ:** `Mid-level`

Trong Spring Boot, một bean Executor tùy chỉnh khiến applicationTaskExecutor được auto-configure tự rút lui; khi đó @EnableAsync dùng bean tên taskExecutor, một executor @Primary, hoặc executor do AsyncConfigurer.getAsyncExecutor() trả về. SchedulingConfigurer chỉ điều khiển các tác vụ @Scheduled, chế độ force giữ lại executor được auto-configure, còn chế độ AspectJ chỉ thay đổi cách weaving.

### #497. Làm thế nào để dùng các TaskExecutor khác nhau cho các phương thức @Async khác nhau?
**Mức độ:** `Mid-level`

Thuộc tính value của @Async chỉ định bean Executor, hoặc một qualifier của nó, sẽ dùng cho phương thức đó, ví dụ một emailExecutor cho các lời gọi IO chậm và một reportExecutor cho công việc nặng về CPU. AsyncConfigurer và các thuộc tính spring.task.execution chỉ định hình executor mặc định duy nhất, và chỉ một bean có thể là @Primary.

### #498. Thuộc tính nào của ThreadPoolTaskExecutor thiết lập số lượng thread cơ sở mà pool luôn giữ lại?
**Mức độ:** `Mid-level`

corePoolSize là số lượng thread mà pool giữ lại ngay cả khi rảnh rỗi; chúng được tạo dần khi có tác vụ đến. maxPoolSize giới hạn tổng số thread, queueCapacity giới hạn kích thước hàng đợi, và khi cả hai đều đã cạn thì RejectedExecutionHandler được chạy. initialPoolSize, minPoolSize và threadCount không phải là thuộc tính của ThreadPoolTaskExecutor.

### #499. Làm thế nào để chỉ định múi giờ cho một biểu thức cron trong @Scheduled?
**Mức độ:** `Mid-level`

Sử dụng thuộc tính zone trong @Scheduled: @Scheduled(cron='0 0 2 * * ?', zone='Europe/Paris'). Mặc định, dùng múi giờ của máy chủ. Hữu ích để đảm bảo thực thi vào một thời điểm cụ thể bất kể máy chủ.

### #500. Một biểu thức cron của Spring (định dạng chuẩn) chứa bao nhiêu trường?
**Mức độ:** `Mid-level`

Một biểu thức cron của Spring chứa 6 trường: giây (0-59), phút (0-59), giờ (0-23), ngày trong tháng (1-31), tháng (1-12 hoặc JAN-DEC), ngày trong tuần (0-7 hoặc SUN-SAT). Định dạng: 'giây phút giờ ngày tháng ngày-trong-tuần'.

### #501. Làm thế nào để thực thi nhiều tác vụ @Scheduled song song?
**Mức độ:** `Mid-level`

ThreadPoolTaskScheduler được Spring Boot auto-configure chỉ dùng một thread duy nhất, nên các tác vụ đã lên lịch phải chờ nhau. Thiết lập spring.task.scheduling.pool.size hoặc tự định nghĩa một bean TaskScheduler để chạy chúng đồng thời. Các thuộc tính spring.task.execution chỉ thay đổi kích thước executor của @Async, và @EnableScheduling chỉ cần khai báo một lần.

### #502. Những kiểu trả về nào được phép cho một phương thức @Async?
**Mức độ:** `Mid-level`

Một phương thức @Async trả về giá trị phải khai báo một kiểu Future: Future, hoặc tốt hơn là CompletableFuture để dễ kết hợp, còn void phù hợp với công việc fire-and-forget. ListenableFuture đã bị loại bỏ trong Spring Framework 7, và Promise hay Observable không thuộc hợp đồng @Async, nên một kiểu trả về thông thường không thể mang kết quả.

### #503. Endpoint Actuator nào cho phép liệt kê các tác vụ đã lên lịch đang hoạt động?
**Mức độ:** `Mid-level`

/actuator/scheduledtasks hiển thị tất cả các tác vụ đã lên lịch: cron, fixedDelay, fixedRate và custom. Hiển thị biểu thức, lần thực thi tiếp theo (nextExecution) và lần thực thi gần nhất (lastExecution). Hữu ích cho monitoring và debugging.

### #504. Với corePoolSize=4, maxPoolSize=16 và queueCapacity=100, khi nào ThreadPoolTaskExecutor tạo thread thứ năm?
**Mức độ:** `Mid-level`

ThreadPoolTaskExecutor tuân theo quy tắc của ThreadPoolExecutor: tác vụ mới được giao cho các core thread, sau đó vào hàng đợi, và các thread bổ sung đến mức maxPoolSize chỉ được tạo khi hàng đợi đã đầy. Với dung lượng hàng đợi mặc định không giới hạn, pool không bao giờ vượt quá corePoolSize, đó là lý do tài liệu Spring Boot đặt một queue-capacity có giới hạn bên cạnh max-size.

### #505. Làm thế nào để cấu hình sử dụng virtual threads (Java 21+) cho các tác vụ @Async trong Spring Boot 3.2+?
**Mức độ:** `Mid-level`

Sử dụng SimpleAsyncTaskExecutor với virtualThreads(true) hoặc đặt spring.threads.virtual.enabled=true. Virtual threads (Project Loom) nhẹ và cho phép hàng triệu thread đồng thời. Lý tưởng cho các tác vụ IO-bound. Yêu cầu Java 21+ và Spring Boot 3.2+.
