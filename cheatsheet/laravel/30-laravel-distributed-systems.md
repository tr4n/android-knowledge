# 30. Laravel Distributed Systems

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#599** (`Senior`) — Outbox pattern trong các hệ thống phân tán Laravel là gì?
- **#600** (`Senior`) — Sự khác biệt chính giữa ShouldQueue và ShouldQueueAfterCommit là gì?
- **#601** (`Senior`) — Tính idempotency trong bối cảnh các hệ thống phân tán Laravel là gì?
- **#602** (`Senior`) — Ưu điểm chính của việc sử dụng event thay vì dispatch job trực tiếp cho giao tiếp giữa các service là gì?
- **#603** (`Senior`) — Trong bối cảnh nào nên sử dụng ShouldBeEncrypted cho queued job?
- **#604** (`Senior`) — Làm thế nào để cấu hình message group cho SQS FIFO queue trong một job Laravel?
- **#605** (`Senior`) — Tại sao sử dụng Event::fake() khi kiểm thử hệ thống phân tán?
- **#606** (`Senior`) — Sự khác biệt giữa ShouldBeUnique và WithoutOverlapping để đảm bảo tính idempotent là gì?
- **#607** (`Senior`) — Làm thế nào để triển khai exponential backoff cho việc retry job Laravel?
- **#608** (`Senior`) — Middleware ThrottlesExceptions có mục đích gì trong một hệ thống phân tán?
- **#609** (`Senior`) — Sự khác biệt giữa tries và retryUntil() để cấu hình việc retry là gì?
- **#610** (`Senior`) — Làm thế nào để ngăn một job thử lại khi gặp exception cụ thể như AuthorizationException?
- **#611** (`Senior`) — Sự khác biệt giữa releaseAfter() và dontRelease() trên middleware WithoutOverlapping là gì?
- **#612** (`Senior`) — Làm thế nào để chia sẻ một lock key giữa nhiều lớp job với WithoutOverlapping?
- **#613** (`Senior`) — Thuộc tính failOnTimeout trong một job Laravel dùng để làm gì?
- **#614** (`Senior`) — Làm thế nào để cấu hình deduplicationId nhằm đảm bảo exactly-once processing trong SQS FIFO?
- **#615** (`Senior`) — Saga pattern là gì và làm thế nào để triển khai cơ bản nó với Laravel queues?
- **#616** (`Senior`) — Làm thế nào để xử lý failed jobs trong một hệ thống phân tán Laravel phục vụ debugging và replay?
- **#617** (`Senior`) — Nên sử dụng chiến lược nào cho việc versioning API trong một hệ thống phân tán Laravel?
- **#618** (`Senior`) — Làm thế nào để triển khai một circuit breaker cơ bản trong Laravel để bảo vệ khỏi cascading failures?
- **#619** (`Senior`) — Sự khác biệt giữa job batching và job chaining trong bối cảnh hệ thống phân tán là gì?
- **#620** (`Senior`) — Làm thế nào để đảm bảo eventual consistency trong một hệ thống phân tán Laravel với events?

---

## Câu hỏi & Câu trả lời nhanh

### #599. Outbox pattern trong các hệ thống phân tán Laravel là gì?
**Mức độ:** `Senior`

outbox pattern lưu trữ messages/events vào một bảng database trong cùng transaction với dữ liệu nghiệp vụ, sau đó gửi chúng một cách bất đồng bộ trong một tiến trình riêng. Điều này đảm bảo messages luôn được gửi ngay cả khi hệ thống crash sau khi commit DB. ShouldQueueAfterCommit của Laravel là một triển khai một phần của pattern này, vì nó chỉ dispatch job sau khi transaction được commit, tránh các race condition khi job thực thi trước khi dữ liệu sẵn sàng.

### #600. Sự khác biệt chính giữa ShouldQueue và ShouldQueueAfterCommit là gì?
**Mức độ:** `Senior`

ShouldQueue dispatch job ngay lập tức vào queue, ngay cả khi transaction DB chưa được commit, điều này có thể gây ra race condition. ShouldQueueAfterCommit chờ tất cả transaction DB được commit trước khi dispatch job, đảm bảo dữ liệu sẵn sàng khi job thực thi. Sử dụng ShouldQueueAfterCommit cho các job phụ thuộc vào dữ liệu vừa được tạo hoặc sửa đổi trong một transaction, ví dụ job gửi email sau khi tạo đơn hàng.

### #601. Tính idempotency trong bối cảnh các hệ thống phân tán Laravel là gì?
**Mức độ:** `Senior`

Tính idempotency có nghĩa là một thao tác có thể được thực thi nhiều lần mà không làm thay đổi kết quả ngoài lần thực thi đầu tiên. Trong Laravel, điều này ngăn chặn các tác dụng phụ không mong muốn trong quá trình retries job hoặc messages bị trùng lặp. Ví dụ, một job tạo đơn hàng có tính idempotency sẽ kiểm tra xem đơn hàng đã tồn tại hay chưa trước khi tạo, tránh trùng lặp nếu job được retry sau một timeout. Sử dụng ShouldBeUnique, WithoutOverlapping hoặc deduplicationId để đảm bảo tính idempotency.

### #602. Ưu điểm chính của việc sử dụng event thay vì dispatch job trực tiếp cho giao tiếp giữa các service là gì?
**Mức độ:** `Senior`

Event cho phép tách rời hoàn toàn giữa các service: service phát ra không biết về các service đăng ký. Điều này giúp dễ dàng thêm listener mới mà không cần sửa đổi mã hiện có. Ví dụ, khi tạo đơn hàng, phát ra OrderCreated cho phép dễ dàng thêm listener để gửi email, cập nhật kho, analytics mà không cần sửa đổi service đơn hàng. Dispatch trực tiếp tạo ra sự kết hợp chặt chẽ và khiến việc phát triển trở nên khó khăn.

### #603. Trong bối cảnh nào nên sử dụng ShouldBeEncrypted cho queued job?
**Mức độ:** `Senior`

ShouldBeEncrypted tự động mã hóa dữ liệu job trước khi đưa vào queue, đảm bảo thông tin nhạy cảm không bị lộ dưới dạng văn bản thuần trong Redis hoặc cơ sở dữ liệu. Điều này bảo vệ chống lại truy cập trái phép vào hệ thống queue. Sử dụng ShouldBeEncrypted cho các job chứa dữ liệu cá nhân, mật khẩu, API token, số thẻ tín dụng, hoặc bất kỳ thông tin bảo mật nào đi qua queue.

### #604. Làm thế nào để cấu hình message group cho SQS FIFO queue trong một job Laravel?
**Mức độ:** `Senior`

Triển khai phương thức messageGroup() trong job trả về một chuỗi xác định message group. Các thông điệp từ cùng một nhóm được xử lý theo thứ tự FIFO nghiêm ngặt, trong khi các thông điệp từ các nhóm khác nhau có thể được xử lý song song. Ví dụ, để xử lý các đơn hàng từ cùng một người dùng theo thứ tự, hãy sử dụng user ID làm message group. Tùy chọn, triển khai deduplicationId() để ngăn chặn các thông điệp trùng lặp trong cửa sổ 5 phút.

### #605. Tại sao sử dụng Event::fake() khi kiểm thử hệ thống phân tán?
**Mức độ:** `Senior`

Event::fake() ngăn chặn việc thực thi listener thực sự trong quá trình kiểm thử, cho phép cô lập logic nghiệp vụ được kiểm thử khỏi các side-effect của event. Sau đó bạn có thể xác minh rằng một event đã được dispatch bằng assertDispatched() mà không kích hoạt các listener thực (gửi email, gọi API bên ngoài, v.v.). Điều này giúp tăng tốc kiểm thử và tránh các phụ thuộc bên ngoài. Ví dụ, kiểm thử việc tạo đơn hàng mà không thực sự gửi email xác nhận.

### #606. Sự khác biệt giữa ShouldBeUnique và WithoutOverlapping để đảm bảo tính idempotent là gì?
**Mức độ:** `Senior`

ShouldBeUnique ngăn một job có cùng uniqueId được thêm vào queue nếu một instance giống hệt đã tồn tại (tính idempotent khi dispatch). WithoutOverlapping ngăn việc thực thi đồng thời các job có cùng khóa, nhưng cho phép nhiều instance giống nhau trong queue (tính idempotent khi thực thi). Dùng ShouldBeUnique để tránh trùng lặp trong queue, ví dụ không tạo hai job thanh toán cho cùng một subscription. Dùng WithoutOverlapping để ngăn cùng một job chạy song song, ví dụ một job đồng bộ với API bên ngoài.

### #607. Làm thế nào để triển khai exponential backoff cho việc retry job Laravel?
**Mức độ:** `Senior`

Định nghĩa phương thức backoff() trong job để trả về một mảng số nguyên biểu diễn độ trễ tính bằng giây cho mỗi lần retry. Ví dụ, return [1, 5, 10] nghĩa là: 1 giây sau lần thất bại thứ 1, 5 giây sau lần thứ 2, 10 giây sau lần thứ 3 và tất cả các lần tiếp theo. Điều này tránh làm quá tải các dịch vụ bên ngoài đang lỗi với việc retry quá thường xuyên. Kết hợp với tries hoặc retryUntil() để giới hạn tổng số lần thử.

### #608. Middleware ThrottlesExceptions có mục đích gì trong một hệ thống phân tán?
**Mức độ:** `Senior`

ThrottlesExceptions triển khai một mẫu gần với circuit breaker bằng cách giải phóng job để retry sau một khoảng trễ nếu một số lượng exception nhất định xảy ra trong một khoảng thời gian cho trước. Ví dụ, ThrottlesExceptions(10, 5 * 60) nghĩa là: nếu 10 exception xảy ra trong 5 phút, giải phóng job với một khoảng trễ (backoff). Điều này tránh dồn dập một dịch vụ bên ngoài đang lỗi bằng việc retry liên tục. Kết hợp với retryUntil() để định nghĩa thời lượng retry tối đa.

### #609. Sự khác biệt giữa tries và retryUntil() để cấu hình việc retry là gì?
**Mức độ:** `Senior`

Thuộc tính tries định nghĩa một số lượng cố định tối đa các lần thử (ví dụ tries = 3 nghĩa là tổng cộng 3 lần thử). Phương thức retryUntil() định nghĩa một thời lượng tối đa mà trong đó job có thể được retry (ví dụ retryUntil trả về now()->plus(minutes: 10) nghĩa là retry trong tối đa 10 phút). Nếu cả hai được định nghĩa, retryUntil() được ưu tiên. Dùng tries để giới hạn số lần thử, retryUntil() để giới hạn tổng thời lượng retry bất kể số lần thử.

### #610. Làm thế nào để ngăn một job thử lại khi gặp exception cụ thể như AuthorizationException?
**Mức độ:** `Senior`

Sử dụng middleware FailOnException với một array các exception cần gây ra thất bại vĩnh viễn mà không retry. Ví dụ, return [new FailOnException([AuthorizationException::class])] đánh dấu job là failed ngay lập tức nếu AuthorizationException được ném ra, mà không thử retry. Điều này tránh lãng phí retry cho các lỗi không tạm thời sẽ không tự khắc phục theo thời gian, như lỗi phân quyền hoặc validation.

### #611. Sự khác biệt giữa releaseAfter() và dontRelease() trên middleware WithoutOverlapping là gì?
**Mức độ:** `Senior`

releaseAfter(60) giải phóng job chồng chéo trở lại queue sau 60 giây để thử lại, cho phép job được xử lý lại khi lock hết hạn. dontRelease() xóa ngay job chồng chéo mà không đưa trở lại queue, tránh mọi retry. Dùng releaseAfter() khi job cần được thử lại sau (ví dụ, chờ một worker khác hoàn tất), dontRelease() khi job chồng chéo không còn ý nghĩa và nên bị loại bỏ.

### #612. Làm thế nào để chia sẻ một lock key giữa nhiều lớp job với WithoutOverlapping?
**Mức độ:** `Senior`

Sử dụng phương thức shared() trên middleware WithoutOverlapping để chia sẻ lock key giữa nhiều lớp job. Ví dụ, (new WithoutOverlapping("status:{$this->provider}"))->shared() trong ProviderIsDown và ProviderIsUp ngăn việc thực thi đồng thời hai job này cho cùng một provider. Nếu không có shared(), mỗi lớp job có namespace lock riêng và có thể chạy song song ngay cả khi cùng key.

### #613. Thuộc tính failOnTimeout trong một job Laravel dùng để làm gì?
**Mức độ:** `Senior`

Đặt failOnTimeout = true đánh dấu job là failed ngay lập tức khi nó vượt quá timeout đã cấu hình, mà không thử retry tự động. Mặc định (failOnTimeout = false), một job bị timeout sẽ tiêu tốn một lần thử và được giải phóng vào queue để retry nếu còn lần thử. Dùng failOnTimeout = true cho các job idempotent mà timeout đồng nghĩa với thất bại vĩnh viễn (ví dụ, một job xử lý batch không thể xử lý lại một phần).

### #614. Làm thế nào để cấu hình deduplicationId nhằm đảm bảo exactly-once processing trong SQS FIFO?
**Mức độ:** `Senior`

Triển khai phương thức deduplicationId() trong job để trả về một định danh duy nhất dựa trên dữ liệu nghiệp vụ của job. SQS FIFO sử dụng ID này để phát hiện và loại bỏ các message trùng lặp trong khung thời gian 5 phút. Ví dụ, đối với một job gia hạn subscription, việc trả về "renewal-{$this->subscription->id}" đảm bảo chỉ một message gia hạn cho subscription này được xử lý ngay cả khi nhiều message được gửi. Kết hợp với messageGroup() để có ordering FIFO.

### #615. Saga pattern là gì và làm thế nào để triển khai cơ bản nó với Laravel queues?
**Mức độ:** `Senior`

Saga pattern điều phối các transaction phân tán trên nhiều service bằng cách sử dụng một chuỗi các transaction cục bộ với cơ chế bù trừ khi thất bại. Trong Laravel, hãy triển khai cơ bản bằng job chaining hoặc batching: mỗi step là một job, và khi một step thất bại, dispatch các job bù trừ để hoàn tác các step trước đó. Ví dụ, đối với việc đặt chuyến đi (chuyến bay + khách sạn + xe), nếu việc đặt xe thất bại, hãy dispatch các job để hủy chuyến bay và khách sạn đã đặt.

### #616. Làm thế nào để xử lý failed jobs trong một hệ thống phân tán Laravel phục vụ debugging và replay?
**Mức độ:** `Senior`

Laravel tự động lưu trữ failed jobs trong bảng failed_jobs cùng với payload đầy đủ, exception và stack trace. Sử dụng Queue::failing() trong AppServiceProvider để ghi log các lỗi với ngữ cảnh bổ sung (correlation ID, user ID, v.v.). Để retry, sử dụng php artisan queue:retry với UUID của job, hoặc queue:retry all cho tất cả failed jobs. Để debugging, phân tích failed jobs trong Horizon hoặc trực tiếp trong bảng failed_jobs nhằm xác định các mẫu lỗi và cải thiện khả năng phục hồi.

### #617. Nên sử dụng chiến lược nào cho việc versioning API trong một hệ thống phân tán Laravel?
**Mức độ:** `Senior`

Sử dụng URL versioning (api/v1/orders, api/v2/orders) vì nó rõ ràng và dễ định tuyến với Laravel. Tạo các controllers riêng cho từng phiên bản để tránh các điều kiện phức tạp. Duy trì các phiên bản cũ trong một giai đoạn deprecation được thông báo cho khách hàng. Sử dụng API Resources để chuyển đổi dữ liệu khác nhau theo từng phiên bản. Tránh phá vỡ khả năng tương thích ngược trong cùng một phiên bản major. Cân nhắc header-based versioning (Accept: application/vnd.api+json;version=2) cho các API RESTful thuần túy hơn.

### #618. Làm thế nào để triển khai một circuit breaker cơ bản trong Laravel để bảo vệ khỏi cascading failures?
**Mức độ:** `Senior`

Sử dụng ThrottlesExceptions làm circuit breaker cơ bản: nó mở circuit sau một số lượng exception nhất định trong một khoảng thời gian, release job với backoff. Để có circuit breaker nâng cao hơn, hãy triển khai một middleware tùy chỉnh theo dõi các lỗi trong Redis với expiration, và bỏ qua lệnh gọi bên ngoài nếu circuit đang mở, trả về lỗi ngay lập tức hoặc giá trị mặc định. Ví dụ, sau 10 lần thất bại trong 5 phút đến một dịch vụ thanh toán, mở circuit trong 1 phút để tránh làm quá tải dịch vụ đang gặp sự cố.

### #619. Sự khác biệt giữa job batching và job chaining trong bối cảnh hệ thống phân tán là gì?
**Mức độ:** `Senior`

Job chaining thực thi các job một cách tuần tự: job tiếp theo chỉ bắt đầu khi job trước đó thành công, lý tưởng cho các workflow có phụ thuộc (bước 1 rồi bước 2). Job batching thực thi các job song song và cho phép theo dõi việc hoàn thành batch bằng callbacks (then, catch, finally), lý tưởng để xử lý dữ liệu song song với tổng hợp cuối cùng. Ví dụ, chaining để tạo đơn hàng rồi gửi email; batching để import 1000 sản phẩm song song rồi kích hoạt thông báo hoàn thành.

### #620. Làm thế nào để đảm bảo eventual consistency trong một hệ thống phân tán Laravel với events?
**Mức độ:** `Senior`

Sử dụng events bất đồng bộ với queued listeners để lan truyền các thay đổi đến các dịch vụ đã đăng ký theo cách tách rời. Mỗi dịch vụ duy trì bản sao dữ liệu của riêng mình và tự cập nhật bằng cách lắng nghe các events liên quan. Sử dụng ShouldQueueAfterCommit để đảm bảo event chỉ được dispatch sau khi commit transaction nguồn. Triển khai idempotence trong listeners để xử lý các bản trùng lặp hoặc retry. Chấp nhận độ trễ lan truyền: dữ liệu cuối cùng sẽ nhất quán nhưng không phải ngay lập tức. Ví dụ, sau khi tạo đơn hàng, dịch vụ kho hàng tự cập nhật bằng cách lắng nghe OrderCreated.
