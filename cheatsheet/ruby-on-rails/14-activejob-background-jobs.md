# 14. ActiveJob & Background Jobs

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#287** (`Mid-level`) — ActiveJob trong Ruby on Rails là gì?
- **#288** (`Mid-level`) — Nên dùng phương thức nào để thực thi một job bất đồng bộ trong ActiveJob?
- **#289** (`Mid-level`) — Sự khác biệt chính giữa perform_later và perform_now trong ActiveJob là gì?
- **#290** (`Mid-level`) — Làm thế nào để định nghĩa queue mặc định cho một job ActiveJob?
- **#291** (`Mid-level`) — GlobalID là gì và vai trò của nó trong ActiveJob là gì?
- **#292** (`Mid-level`) — Queue adapter mặc định của ActiveJob trong môi trường development là gì?
- **#293** (`Mid-level`) — Làm thế nào để cấu hình queue adapter trong một ứng dụng Rails?
- **#294** (`Mid-level`) — Sidekiq là gì và tại sao nó phổ biến như một backend cho job?
- **#295** (`Mid-level`) — Làm thế nào để lên lịch thực thi một job vào một ngày/giờ cụ thể với ActiveJob?
- **#296** (`Mid-level`) — Làm thế nào để xử lý lỗi và cấu hình tự động retry trong một job ActiveJob?
- **#297** (`Mid-level`) — Sự khác biệt giữa retry_on và discard_on trong ActiveJob là gì?
- **#298** (`Mid-level`) — DelayedJob là gì và nó khác Sidekiq như thế nào?
- **#299** (`Mid-level`) — Làm thế nào để kiểm thử các job ActiveJob trong một ứng dụng Rails?
- **#300** (`Mid-level`) — Làm thế nào để sử dụng callback (hook) trong một job ActiveJob?
- **#301** (`Mid-level`) — Vấn đề gì có thể xảy ra nếu một đối tượng ActiveRecord bị xóa trước khi một job thực thi?
- **#302** (`Mid-level`) — Làm thế nào để ưu tiên các job trong các queue khác nhau với ActiveJob?
- **#303** (`Mid-level`) — Làm thế nào để lấy định danh duy nhất của một job đã được đưa vào hàng đợi trong ActiveJob?
- **#304** (`Mid-level`) — Thực hành tốt nhất để truyền đối số cho một job ActiveJob là gì?
- **#305** (`Mid-level`) — Làm thế nào để cấu hình exponential backoff cho các lần retry trong ActiveJob?
- **#306** (`Mid-level`) — Làm thế nào để tạo một job mới bằng generator của Rails?

---

## Câu hỏi & Câu trả lời nhanh

### #287. ActiveJob trong Ruby on Rails là gì?
**Mức độ:** `Mid-level`

ActiveJob là một framework tích hợp sẵn của Rails, cung cấp một giao diện thống nhất để khai báo các job và chạy chúng trên nhiều backend queuing khác nhau như Sidekiq, Resque hoặc DelayedJob. Nó cho phép chuyển đổi backend mà không cần sửa đổi code của job, mang lại một lớp trừu tượng chuẩn hóa cho việc xử lý nền bất đồng bộ.

### #288. Nên dùng phương thức nào để thực thi một job bất đồng bộ trong ActiveJob?
**Mức độ:** `Mid-level`

Phương thức perform_later đưa job vào hàng đợi để backend queuing đã cấu hình thực thi bất đồng bộ. Job được đặt vào một hàng đợi và sẽ được một worker xử lý sau. Khác với perform_now thực thi job ngay lập tức và đồng bộ, perform_later giải phóng thread chính và cải thiện khả năng phản hồi của ứng dụng.

### #289. Sự khác biệt chính giữa perform_later và perform_now trong ActiveJob là gì?
**Mức độ:** `Mid-level`

perform_later đưa job vào hàng đợi để một worker thực thi bất đồng bộ sau, trong khi perform_now thực thi job ngay lập tức và đồng bộ trong tiến trình hiện tại. perform_now hữu ích cho việc kiểm thử hoặc khi cần thực thi ngay, nhưng nó chặn thread gọi cho đến khi job hoàn thành.

### #290. Làm thế nào để định nghĩa queue mặc định cho một job ActiveJob?
**Mức độ:** `Mid-level`

Phương thức lớp queue_as chỉ định queue mà các instance của job sẽ được đặt vào. Điều này cho phép tổ chức các job theo mức độ ưu tiên hoặc loại xử lý. Ví dụ, queue_as :mailers cho email hoặc queue_as :critical cho các tác vụ khẩn cấp. Backend queuing phải được cấu hình để xử lý các queue này.

### #291. GlobalID là gì và vai trò của nó trong ActiveJob là gì?
**Mức độ:** `Mid-level`

GlobalID là một thư viện tạo các định danh URI duy nhất cho các đối tượng ActiveRecord. ActiveJob sử dụng GlobalID để tự động tuần tự hóa các đối tượng được truyền vào làm đối số. Thay vì lưu toàn bộ đối tượng, chỉ có GlobalID được lưu, và đối tượng được tải lại từ cơ sở dữ liệu khi job thực thi.

### #292. Queue adapter mặc định của ActiveJob trong môi trường development là gì?
**Mức độ:** `Mid-level`

Queue adapter mặc định của ActiveJob là :async, sử dụng một thread pool trong bộ nhớ. Backend này tiện lợi cho việc phát triển vì không cần phụ thuộc bên ngoài. Tuy nhiên, các job không tồn tại sau khi khởi động lại server và không được khuyến nghị cho production, nơi các giải pháp như Sidekiq được ưu tiên.

### #293. Làm thế nào để cấu hình queue adapter trong một ứng dụng Rails?
**Mức độ:** `Mid-level`

Queue adapter được cấu hình thông qua config.active_job.queue_adapter trong các file cấu hình môi trường hoặc application.rb. Ví dụ, config.active_job.queue_adapter = :sidekiq để sử dụng Sidekiq. Cấu hình này cho phép thay đổi backend mà không cần sửa code của job, giúp việc chuyển đổi giữa các hệ thống queuing khác nhau dễ dàng hơn.

### #294. Sidekiq là gì và tại sao nó phổ biến như một backend cho job?
**Mức độ:** `Mid-level`

Sidekiq là một framework xử lý job nền sử dụng Redis để lưu trữ các job đang chờ. Sự phổ biến của nó đến từ hiệu năng tuyệt vời nhờ multi-threading, độ tin cậy với khả năng lưu trữ bền vững của Redis, giao diện giám sát web tích hợp sẵn, và hỗ trợ native cho việc tự động retry với exponential backoff.

### #295. Làm thế nào để lên lịch thực thi một job vào một ngày/giờ cụ thể với ActiveJob?
**Mức độ:** `Mid-level`

Phương thức set cấu hình việc thực thi job bị trì hoãn. Dùng set(wait_until: datetime) hoặc set(wait: duration), job được lưu cùng một timestamp và được backend thực thi vào thời điểm đã chỉ định. Ví dụ, MyJob.set(wait: 1.hour).perform_later(data) sẽ thực thi job sau một giờ.

### #296. Làm thế nào để xử lý lỗi và cấu hình tự động retry trong một job ActiveJob?
**Mức độ:** `Mid-level`

ActiveJob cung cấp phương thức retry_on để cấu hình tự động retry cho một exception cụ thể. Bạn có thể định nghĩa số lần thử, độ trễ giữa mỗi lần retry bằng wait, và một hành động để thực thi nếu tất cả các lần thử đều thất bại. discard_on cho phép bỏ qua một số exception mà không retry hay lan truyền lỗi.

### #297. Sự khác biệt giữa retry_on và discard_on trong ActiveJob là gì?
**Mức độ:** `Mid-level`

retry_on cấu hình job để tự động thử lại việc thực thi khi một exception cụ thể được ném ra, với số lần thử và độ trễ có thể cấu hình. discard_on khiến job bị loại bỏ một cách âm thầm mà không retry hay lan truyền exception khi lỗi được chỉ định xảy ra, hữu ích cho các lỗi không thể khôi phục như một bản ghi đã bị xóa.

### #298. DelayedJob là gì và nó khác Sidekiq như thế nào?
**Mức độ:** `Mid-level`

DelayedJob lưu trữ các job trong một bảng cơ sở dữ liệu SQL thay vì dùng Redis như Sidekiq. Cách tiếp cận này đơn giản hóa hạ tầng vì không cần dịch vụ bên ngoài. Tuy nhiên, DelayedJob thường kém hiệu năng hơn Sidekiq với tải cao vì các truy vấn SQL chậm hơn các thao tác Redis trong bộ nhớ.

### #299. Làm thế nào để kiểm thử các job ActiveJob trong một ứng dụng Rails?
**Mức độ:** `Mid-level`

Rails cung cấp các test helper cho ActiveJob. Dùng module ActiveJob::TestHelper, bạn có các assertion như assert_enqueued_with và perform_enqueued_jobs. Test adapter có thể được cấu hình để tích lũy các job mà không thực thi chúng, cho phép xác minh rằng một job đã được đưa vào hàng đợi đúng cách với đúng đối số.

### #300. Làm thế nào để sử dụng callback (hook) trong một job ActiveJob?
**Mức độ:** `Mid-level`

ActiveJob hỗ trợ nhiều callback: before_enqueue, around_enqueue, after_enqueue cho việc đưa vào hàng đợi, và before_perform, around_perform, after_perform cho việc thực thi. Các callback này cho phép thêm logic xuyên suốt như logging, xác thực, hoặc đo lường hiệu năng mà không cần sửa phương thức perform chính.

### #301. Vấn đề gì có thể xảy ra nếu một đối tượng ActiveRecord bị xóa trước khi một job thực thi?
**Mức độ:** `Mid-level`

Vì ActiveJob sử dụng GlobalID để tuần tự hóa các đối tượng ActiveRecord, nếu đối tượng bị xóa giữa lúc đưa vào hàng đợi và lúc thực thi job, một exception ActiveRecord::RecordNotFound sẽ được ném ra trong quá trình giải tuần tự hóa. Khuyến nghị dùng discard_on ActiveRecord::RecordNotFound để xử lý trường hợp phổ biến này một cách nhẹ nhàng.

### #302. Làm thế nào để ưu tiên các job trong các queue khác nhau với ActiveJob?
**Mức độ:** `Mid-level`

Việc ưu tiên được thực hiện bằng cách tạo nhiều queue và cấu hình các worker để xử lý chúng theo một thứ tự cụ thể. Với Sidekiq, có thể định nghĩa trọng số cho mỗi queue. Các job sử dụng queue_as để chỉ định queue của chúng, và file sidekiq.yml cấu hình thứ tự xử lý bằng các mức ưu tiên dạng số hoặc tỷ lệ.

### #303. Làm thế nào để lấy định danh duy nhất của một job đã được đưa vào hàng đợi trong ActiveJob?
**Mức độ:** `Mid-level`

Mỗi job ActiveJob có một thuộc tính job_id là một UUID duy nhất được tạo tự động. Định danh này có thể được lấy sau khi gọi perform_later thông qua giá trị trả về của phương thức, ví dụ job = MyJob.perform_later(data); job.job_id. Nó cho phép theo dõi và nhận diện các job trong log và các công cụ giám sát.

### #304. Thực hành tốt nhất để truyền đối số cho một job ActiveJob là gì?
**Mức độ:** `Mid-level`

ActiveJob khuyến nghị truyền các kiểu đơn giản có thể tuần tự hóa (string, integer, array, hash) hoặc các đối tượng ActiveRecord sẽ được chuyển đổi qua GlobalID. Nên tránh truyền các đối tượng phức tạp không thể tuần tự hóa. Đối với các đối tượng ActiveRecord, nên truyền trực tiếp đối tượng thay vì ID của nó vì GlobalID tự động xử lý việc tuần tự hóa.

### #305. Làm thế nào để cấu hình exponential backoff cho các lần retry trong ActiveJob?
**Mức độ:** `Mid-level`

Tùy chọn wait của retry_on chấp nhận symbol :exponentially_longer để bật exponential backoff tự động. Độ trễ tăng lên giữa mỗi lần retry theo công thức (attempts ** 4) + 2 giây. Bạn cũng có thể truyền một block tùy chỉnh để định nghĩa chiến lược backoff riêng dựa trên số lần thử.

### #306. Làm thế nào để tạo một job mới bằng generator của Rails?
**Mức độ:** `Mid-level`

Lệnh rails generate job JobName tạo một file job trong app/jobs với cấu trúc cơ bản kế thừa từ ApplicationJob. Generator cũng tạo một file test tương ứng. Tên job có thể bao gồm namespace với dấu gạch chéo, ví dụ rails generate job email/welcome để tạo Email::WelcomeJob.
