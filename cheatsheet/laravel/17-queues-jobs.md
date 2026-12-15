# 17. Queues & Jobs

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#333** (`Mid-level`) — Driver queue nào của Laravel sử dụng cơ sở dữ liệu để lưu trữ các job?
- **#334** (`Mid-level`) — Lệnh Artisan nào tạo một class job mới?
- **#335** (`Mid-level`) — Logic nghiệp vụ cần thực thi nằm trong phương thức nào của một class Job?
- **#336** (`Mid-level`) — Tại sao nên dùng queue để gửi email trong một ứng dụng Laravel?
- **#337** (`Mid-level`) — Phương thức nào dispatch một job theo cách đồng bộ mà không qua queue?
- **#338** (`Mid-level`) — Làm thế nào để cấu hình số lần thử tối đa cho một job?
- **#339** (`Mid-level`) — Lệnh nào khởi động một queue worker để xử lý các job đang chờ?
- **#340** (`Mid-level`) — Làm thế nào để xử lý lỗi job bằng một phương thức tùy chỉnh?
- **#341** (`Mid-level`) — Sự khác biệt giữa queue:work và queue:listen là gì?
- **#342** (`Mid-level`) — Làm thế nào để trì hoãn việc thực thi một job thêm 10 phút?
- **#343** (`Mid-level`) — Middleware job nào ngăn chặn việc thực thi đồng thời nhiều phiên bản của cùng một job?
- **#344** (`Mid-level`) — Làm thế nào để giới hạn tốc độ thực thi của một job ở mức 10 lần mỗi phút?
- **#345** (`Mid-level`) — Làm thế nào để chỉ định một job nên được dispatch trên queue connection nào?
- **#346** (`Mid-level`) — Lệnh nào dọn dẹp các failed job cũ hơn 48 giờ?
- **#347** (`Mid-level`) — Làm thế nào để tự động retry tất cả các failed job?
- **#348** (`Mid-level`) — Vai trò của tham số timeout trong một job là gì?
- **#349** (`Mid-level`) — Làm thế nào để tạo một batch job với xử lý thành công và thất bại?
- **#350** (`Mid-level`) — Phương thức nào liên kết nhiều job để chúng thực thi tuần tự?
- **#351** (`Mid-level`) — Làm thế nào để cấu hình mức độ ưu tiên của queue để xử lý một số job trước những job khác?
- **#352** (`Mid-level`) — Lợi ích của việc sử dụng Laravel Horizon để quản lý queue là gì?
- **#353** (`Mid-level`) — Làm thế nào để dispatch một job chỉ sau khi một giao dịch cơ sở dữ liệu được commit?
- **#354** (`Mid-level`) — Làm thế nào để cấu hình exponential backoff cho các lần thử lại của một job?

---

## Câu hỏi & Câu trả lời nhanh

### #333. Driver queue nào của Laravel sử dụng cơ sở dữ liệu để lưu trữ các job?
**Mức độ:** `Mid-level`

Driver database lưu trữ các job trong một bảng của Laravel (thường là 'jobs'). Điều này tránh phải cài đặt Redis hoặc các hệ thống bên ngoài khác, giúp đơn giản hóa việc triển khai ban đầu. Với khối lượng lớn hoặc hiệu năng quan trọng, nên ưu tiên Redis hoặc SQS vì chúng mang lại hiệu năng và khả năng mở rộng tốt hơn.

### #334. Lệnh Artisan nào tạo một class job mới?
**Mức độ:** `Mid-level`

Lệnh 'php artisan make:job' tạo một class job mới trong thư mục app/Jobs. Class này chứa một method handle sẽ được thực thi bởi queue worker. Cấu trúc được tạo cũng bao gồm các trait hữu ích như Dispatchable, InteractsWithQueue và Queueable để hỗ trợ việc quản lý job.

### #335. Logic nghiệp vụ cần thực thi nằm trong phương thức nào của một class Job?
**Mức độ:** `Mid-level`

Phương thức handle chứa logic nghiệp vụ của job. Laravel tự động gọi nó khi job được worker xử lý. Phương thức này hỗ trợ dependency injection thông qua service container, cho phép tiêm các service trực tiếp vào chữ ký của phương thức để cải thiện khả năng kiểm thử và bảo trì mã.

### #336. Tại sao nên dùng queue để gửi email trong một ứng dụng Laravel?
**Mức độ:** `Mid-level`

Queue cho phép hoãn các tác vụ tốn thời gian như gửi email để cải thiện thời gian phản hồi mà người dùng cảm nhận. Thay vì chặn request HTTP trong suốt quá trình kết nối SMTP và gửi đi, job được đưa vào queue và xử lý ở chế độ nền bởi một worker chuyên dụng. Điều này cải thiện đáng kể trải nghiệm người dùng và cho phép xử lý khối lượng gửi lớn mà không làm quá tải máy chủ web.

### #337. Phương thức nào dispatch một job theo cách đồng bộ mà không qua queue?
**Mức độ:** `Mid-level`

Phương thức dispatchSync thực thi job ngay lập tức trong tiến trình hiện tại mà không đưa nó vào queue. Điều này hữu ích cho việc kiểm thử hoặc các tình huống cần thực thi ngay, nhưng làm mất đi các lợi ích của queue như cải thiện thời gian phản hồi. Trong môi trường production, nên ưu tiên dispatch để thực thi bất đồng bộ, trừ những trường hợp cụ thể đòi hỏi xử lý đồng bộ.

### #338. Làm thế nào để cấu hình số lần thử tối đa cho một job?
**Mức độ:** `Mid-level`

Thuộc tính tries định nghĩa số lần thử tối đa trước khi job bị đánh dấu là thất bại. Theo mặc định, Laravel sẽ thử lại vô hạn. Đặt tries thành 3 hoặc 5 là cách làm phổ biến để tránh vòng lặp vô hạn, đồng thời vẫn cho phép khôi phục khỏi các lỗi tạm thời như kết nối API không ổn định hoặc cơ sở dữ liệu tạm thời không khả dụng.

### #339. Lệnh nào khởi động một queue worker để xử lý các job đang chờ?
**Mức độ:** `Mid-level`

Lệnh 'php artisan queue:work' khởi động một worker xử lý liên tục các job từ queue. Tiến trình này luôn hoạt động và tiêu thụ các job ngay khi chúng đến. Trong môi trường production, hãy dùng một trình quản lý tiến trình như Supervisor để đảm bảo worker tự động khởi động lại sau khi gặp sự cố hoặc sau một lần triển khai cần nạp lại mã.

### #340. Làm thế nào để xử lý lỗi job bằng một phương thức tùy chỉnh?
**Mức độ:** `Mid-level`

Định nghĩa một phương thức failed trong lớp Job cho phép xử lý lỗi sau khi đã dùng hết các lần thử lại. Phương thức này nhận exception làm tham số và có thể ghi log lỗi, thông báo cho quản trị viên hoặc dọn dẹp tài nguyên. Đây là điểm trung tâm để triển khai chiến lược khôi phục hoặc cảnh báo khi các job quan trọng như thanh toán hoặc đồng bộ dữ liệu thất bại hoàn toàn.

### #341. Sự khác biệt giữa queue:work và queue:listen là gì?
**Mức độ:** `Mid-level`

queue:work giữ framework trong bộ nhớ giữa các job để có hiệu suất tốt hơn, trong khi queue:listen khởi động lại framework cho mỗi job, phản ánh ngay lập tức các thay đổi mã nhưng với chi phí đáng kể. Trong môi trường production, luôn dùng queue:work vì hiệu suất vượt trội và khởi động lại worker thủ công sau khi triển khai thông qua queue:restart hoặc Supervisor.

### #342. Làm thế nào để trì hoãn việc thực thi một job thêm 10 phút?
**Mức độ:** `Mid-level`

Phương thức delay cho phép chỉ định một khoảng trễ trước khi thực thi job. Truyền now()->addMinutes(10) hoặc Carbon::now()->addMinutes(10) sẽ lên lịch cho job 10 phút sau. Điều này hữu ích để giãn cách các lệnh gọi API, triển khai lời nhắc trì hoãn hoặc quản lý các quy trình theo thời gian như email theo dõi hoặc xác minh thanh toán bị trì hoãn.

### #343. Middleware job nào ngăn chặn việc thực thi đồng thời nhiều phiên bản của cùng một job?
**Mức độ:** `Mid-level`

Middleware WithoutOverlapping sử dụng một lock để đảm bảo chỉ một phiên bản job được thực thi tại một thời điểm. Nếu một phiên bản mới được dispatch trong khi phiên bản khác đang chạy, nó sẽ được giải phóng ngay lập tức hoặc đưa vào hàng đợi tùy theo cấu hình. Điều này thiết yếu cho các job sửa đổi tài nguyên dùng chung hoặc gọi các API không hỗ trợ yêu cầu đồng thời.

### #344. Làm thế nào để giới hạn tốc độ thực thi của một job ở mức 10 lần mỗi phút?
**Mức độ:** `Mid-level`

Middleware RateLimited cho phép giới hạn số lần thực thi của một job trong một khoảng thời gian nhất định. Sử dụng RateLimited::perMinute(10) trong phương thức middleware của job giới hạn việc thực thi ở mức 10 job mỗi phút. Các job vượt mức sẽ tự động được trả lại queue để xử lý sau. Điều này bảo vệ các API bên ngoài khỏi việc vượt hạn ngạch hoặc các dịch vụ khỏi tải quá mức.

### #345. Làm thế nào để chỉ định một job nên được dispatch trên queue connection nào?
**Mức độ:** `Mid-level`

Phương thức onConnection chỉ định queue connection khi dispatch. Điều này hữu ích để định tuyến các job đến các backend khác nhau (Redis, SQS, database) dựa trên đặc điểm của chúng. Ví dụ, định tuyến các job quan trọng đến Redis để có tốc độ và các job ưu tiên thấp hơn đến database để giảm chi phí hạ tầng hoặc cô lập khối lượng công việc.

### #346. Lệnh nào dọn dẹp các failed job cũ hơn 48 giờ?
**Mức độ:** `Mid-level`

Lệnh 'queue:prune-failed --hours=48' xóa các failed job cũ hơn 48 giờ khỏi bảng failed_jobs. Điều này ngăn việc tích lũy dữ liệu không cần thiết và duy trì hiệu suất database. Lên lịch lệnh này thường xuyên qua Laravel scheduler giúp giữ bảng failed_jobs ở kích thước hợp lý đồng thời vẫn lưu giữ lịch sử gần đây để gỡ lỗi.

### #347. Làm thế nào để tự động retry tất cả các failed job?
**Mức độ:** `Mid-level`

Lệnh 'queue:retry all' đưa tất cả các job từ bảng failed_jobs trở lại queue để thử lại. Điều này hữu ích sau khi sửa một lỗi hệ thống hoặc khôi phục một dịch vụ bên ngoài. Để retry một job cụ thể, hãy dùng UUID của nó thay vì 'all'. Trước khi retry hàng loạt, hãy phân tích nguyên nhân thất bại để tránh làm quá tải hệ thống với các job chắc chắn sẽ lại thất bại.

### #348. Vai trò của tham số timeout trong một job là gì?
**Mức độ:** `Mid-level`

Thuộc tính timeout xác định thời gian thực thi tối đa của một job tính bằng giây trước khi worker kết thúc nó. Điều này ngăn các job bị treo chiếm dụng worker vô thời hạn. Đặt timeout phù hợp (30-120 giây tùy job) bảo vệ khỏi deadlock, các lệnh gọi API không phản hồi hoặc vòng lặp vô hạn ngoài ý muốn. Worker sẽ tự động retry hoặc đánh dấu job là failed tùy theo cấu hình.

### #349. Làm thế nào để tạo một batch job với xử lý thành công và thất bại?
**Mức độ:** `Mid-level`

Facade Bus::batch tạo một batch job với các callback then (thành công hoàn toàn), catch (có ít nhất một thất bại) và finally (trong mọi trường hợp). Điều này điều phối nhiều job và chỉ thực thi một hành động cuối cùng khi tất cả đều thành công, chẳng hạn như tạo báo cáo sau khi xử lý nhiều tệp hoặc thông báo cho người dùng sau khi import dữ liệu theo lô.

### #350. Phương thức nào liên kết nhiều job để chúng thực thi tuần tự?
**Mức độ:** `Mid-level`

Phương thức withChain chỉ định một chuỗi job để thực thi sau job chính. Nếu một job trong chuỗi thất bại, các job tiếp theo sẽ không được thực thi. Điều này lý tưởng cho các quy trình tuyến tính như xử lý một hình ảnh, sau đó xuất bản nó, rồi thông báo cho người dùng, trong đó mỗi bước phụ thuộc vào sự thành công của bước trước và phải thực thi theo thứ tự nghiêm ngặt.

### #351. Làm thế nào để cấu hình mức độ ưu tiên của queue để xử lý một số job trước những job khác?
**Mức độ:** `Mid-level`

Dispatch job đến các queue có tên khác nhau (onQueue) rồi khởi chạy queue:work liệt kê các queue theo mức độ ưu tiên (--queue=high,default,low) sẽ xử lý job high trước default trước low. Worker tiêu thụ hoàn toàn high trước khi chuyển sang default. Điều này ưu tiên các job quan trọng như thanh toán hoặc thông báo khẩn cấp trong khi xử lý các tác vụ bảo trì ở chế độ nền.

### #352. Lợi ích của việc sử dụng Laravel Horizon để quản lý queue là gì?
**Mức độ:** `Mid-level`

Laravel Horizon cung cấp một dashboard thanh lịch để giám sát queue với các chỉ số thời gian thực, quản lý worker tự động theo tải, hệ thống cảnh báo và lịch sử job chi tiết. Nó đơn giản hóa việc mở rộng worker theo lưu lượng, mang lại khả năng hiển thị hiệu suất đầy đủ và tạo điều kiện gỡ lỗi với thông tin chi tiết về thời gian thực thi, tỷ lệ thất bại và phân bố job trên các queue.

### #353. Làm thế nào để dispatch một job chỉ sau khi một giao dịch cơ sở dữ liệu được commit?
**Mức độ:** `Mid-level`

Phương thức afterCommit đảm bảo job chỉ được dispatch nếu giao dịch bao quanh thành công. Nếu giao dịch bị rollback, job sẽ không bao giờ được đưa vào queue. Điều này tránh các vấn đề về tính nhất quán như gửi email xác nhận trong khi việc tạo tài khoản đã thất bại. Định nghĩa afterCommit trực tiếp trong lớp Job hoặc chain khi dispatch tùy theo nhu cầu nhất quán giao dịch.

### #354. Làm thế nào để cấu hình exponential backoff cho các lần thử lại của một job?
**Mức độ:** `Mid-level`

Định nghĩa thuộc tính backoff bằng một mảng các độ trễ tăng dần (ví dụ [1, 5, 10]) hoặc trả về một mảng từ một phương thức backoff sẽ giãn cách dần các lần thử lại. Lần thử lại đầu tiên chờ 1 giây, lần thứ hai 5 giây, lần thứ ba 10 giây. Điều này giảm tải cho các dịch vụ bên ngoài khi xảy ra sự cố và tăng khả năng thành công bằng cách cho phép nhiều thời gian phục hồi hơn giữa các lần thử.
