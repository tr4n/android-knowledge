# 23. Django & Celery

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#477** (`Senior`) — Vai trò chính của Celery trong một ứng dụng Django là gì?
- **#478** (`Senior`) — Thành phần nào của Celery chịu trách nhiệm lưu trữ các message task đang chờ?
- **#479** (`Senior`) — Làm thế nào để định nghĩa một task Celery cơ bản trong ứng dụng Django?
- **#480** (`Senior`) — Sự khác biệt giữa task.delay() và task.apply_async() là gì?
- **#481** (`Senior`) — Tệp nào thường được tạo ở thư mục gốc của dự án Django để cấu hình Celery?
- **#482** (`Senior`) — Làm thế nào để cấu hình một task định kỳ với Celery Beat?
- **#483** (`Senior`) — Tùy chọn nào của apply_async() cho phép trì hoãn việc thực thi task trong 60 giây?
- **#484** (`Senior`) — Làm thế nào để cấu hình chiến lược retry tự động cho một task Celery?
- **#485** (`Senior`) — Vai trò của result backend trong Celery là gì?
- **#486** (`Senior`) — Làm thế nào để định tuyến các task cụ thể tới các queue chuyên dụng trong Celery?
- **#487** (`Senior`) — Lệnh nào khởi động một Celery worker cho dự án Django?
- **#488** (`Senior`) — Công cụ monitoring nào cho phép trực quan hóa các task Celery theo thời gian thực?
- **#489** (`Senior`) — Làm thế nào để liên kết nhiều task Celery để chúng thực thi tuần tự?
- **#490** (`Senior`) — Sự khác biệt giữa group() và chord() trong Celery là gì?
- **#491** (`Senior`) — Làm thế nào để truy cập đối tượng request của một task Celery để lấy ID hoặc số lần retry?
- **#492** (`Senior`) — Tùy chọn nào cho phép thiết lập thời gian thực thi tối đa cho một task Celery?
- **#493** (`Senior`) — Làm thế nào để ngăn việc thực thi đồng thời cùng một task với cùng các đối số?
- **#494** (`Senior`) — Cách thực hành tốt nhất để xử lý các giao dịch cơ sở dữ liệu trong các task Celery là gì?
- **#495** (`Senior`) — Làm thế nào để cấu hình Celery Beat sử dụng cơ sở dữ liệu Django làm nơi lưu trữ schedule?
- **#496** (`Senior`) — Chiến lược backoff nào được khuyến nghị cho việc retry các task gọi API bên ngoài?
- **#497** (`Senior`) — Làm thế nào để kiểm tra các worker Celery đang hoạt động và các task đang chạy của chúng từ dòng lệnh?
- **#498** (`Senior`) — Làm thế nào để xử lý đúng cách việc tắt một worker Celery nhằm tránh mất các task đang chạy?

---

## Câu hỏi & Câu trả lời nhanh

### #477. Vai trò chính của Celery trong một ứng dụng Django là gì?
**Mức độ:** `Senior`

Celery là một hàng đợi task bất đồng bộ phân tán cho phép thực thi các thao tác chạy lâu hoặc tốn nhiều tài nguyên ở chế độ nền, mà không chặn các request HTTP. Điều này cải thiện trải nghiệm người dùng bằng cách làm cho ứng dụng phản hồi nhanh hơn, đặc biệt khi gửi email, xử lý hình ảnh hoặc tính toán nặng.

### #478. Thành phần nào của Celery chịu trách nhiệm lưu trữ các message task đang chờ?
**Mức độ:** `Senior`

Message broker (như Redis hoặc RabbitMQ) là thành phần trung tâm lưu trữ các message task đang chờ thực thi. Nó hoạt động như trung gian giữa bên tạo task (Django) và các Celery worker tiêu thụ và thực thi các task này.

### #479. Làm thế nào để định nghĩa một task Celery cơ bản trong ứng dụng Django?
**Mức độ:** `Senior`

Một task Celery được định nghĩa bằng cách sử dụng decorator @shared_task hoặc @app.task trên một hàm Python. Decorator @shared_task được ưu tiên vì nó cho phép tái sử dụng task trên các ứng dụng khác nhau mà không phụ thuộc vào một instance Celery cụ thể.

### #480. Sự khác biệt giữa task.delay() và task.apply_async() là gì?
**Mức độ:** `Senior`

Phương thức delay() là một cách viết tắt đơn giản hóa của apply_async(), chỉ chấp nhận các đối số vị trí và từ khóa của task. apply_async() cung cấp khả năng kiểm soát chi tiết hơn với các tùy chọn bổ sung như countdown, eta, expires, queue hoặc retry_policy để tùy chỉnh việc thực thi.

### #481. Tệp nào thường được tạo ở thư mục gốc của dự án Django để cấu hình Celery?
**Mức độ:** `Senior`

Tệp celery.py được tạo trong thư mục dự án Django (bên cạnh settings.py) để khởi tạo ứng dụng Celery. Nó cấu hình instance Celery, tải cấu hình từ settings của Django và tự động phát hiện các task được định nghĩa trong các ứng dụng.

### #482. Làm thế nào để cấu hình một task định kỳ với Celery Beat?
**Mức độ:** `Senior`

Các task định kỳ được cấu hình thông qua setting CELERY_BEAT_SCHEDULE, định nghĩa một dictionary với tên task, lịch trình (crontab hoặc khoảng thời gian) và tùy chọn các đối số. Celery Beat đọc cấu hình này và gửi các task đến broker theo lịch trình đã định.

### #483. Tùy chọn nào của apply_async() cho phép trì hoãn việc thực thi task trong 60 giây?
**Mức độ:** `Senior`

Tùy chọn countdown cho phép trì hoãn việc thực thi task trong số giây được chỉ định. Ngoài ra, eta cho phép chỉ định ngày/giờ chính xác để thực thi. Các tùy chọn này hữu ích để hoãn các thao tác không khẩn cấp hoặc lên lịch hành động vào một thời điểm cụ thể.

### #484. Làm thế nào để cấu hình chiến lược retry tự động cho một task Celery?
**Mức độ:** `Senior`

Các tham số autoretry_for, retry_backoff và max_retries trong decorator @shared_task cho phép cấu hình retry tự động. autoretry_for chỉ định các exception kích hoạt retry, retry_backoff bật độ trễ theo cấp số nhân giữa các lần thử, và max_retries giới hạn số lần thử.

### #485. Vai trò của result backend trong Celery là gì?
**Mức độ:** `Senior`

result backend lưu trữ kết quả và trạng thái của các task đã thực thi. Nó cho phép lấy kết quả của một task qua task.get(), kiểm tra trạng thái của nó (pending, started, success, failure) và theo dõi lịch sử thực thi. Redis, cơ sở dữ liệu Django hoặc RPC là các backend phổ biến.

### #486. Làm thế nào để định tuyến các task cụ thể tới các queue chuyên dụng trong Celery?
**Mức độ:** `Senior`

Cài đặt CELERY_TASK_ROUTES cho phép định nghĩa các quy tắc định tuyến liên kết task với các queue cụ thể. Điều này cho phép cô lập các task quan trọng, ưu tiên một số thao tác nhất định, hoặc phân phối tải tới các worker chuyên dụng cho các loại task cụ thể.

### #487. Lệnh nào khởi động một Celery worker cho dự án Django?
**Mức độ:** `Senior`

Lệnh celery -A project worker khởi động một Celery worker, trong đó 'project' là tên của module chứa instance Celery (thường là tên dự án Django). Các tùy chọn --loglevel và --concurrency cho phép cấu hình mức log và số tiến trình song song.

### #488. Công cụ monitoring nào cho phép trực quan hóa các task Celery theo thời gian thực?
**Mức độ:** `Senior`

Flower là công cụ monitoring chính thức cho Celery. Nó cung cấp giao diện web để giám sát worker, trực quan hóa các task đang chạy, xem lịch sử và phân tích các chỉ số hiệu năng. Nó được khởi động bằng lệnh celery -A project flower.

### #489. Làm thế nào để liên kết nhiều task Celery để chúng thực thi tuần tự?
**Mức độ:** `Senior`

Primitive chain() cho phép liên kết các task, trong đó kết quả của mỗi task được truyền làm đối số cho task tiếp theo. Điều này tạo ra một pipeline thực thi tuần tự. Các primitive khác như group() (song song) và chord() (song song rồi callback) cung cấp các mẫu kết hợp khác.

### #490. Sự khác biệt giữa group() và chord() trong Celery là gì?
**Mức độ:** `Senior`

group() thực thi nhiều task song song và trả về kết quả của chúng riêng lẻ. chord() cũng thực thi task song song nhưng chờ tất cả hoàn tất trước khi gọi một task callback với toàn bộ kết quả đã tổng hợp làm đối số.

### #491. Làm thế nào để truy cập đối tượng request của một task Celery để lấy ID hoặc số lần retry?
**Mức độ:** `Senior`

Tham số bind=True trong decorator @shared_task tiêm self làm đối số đầu tiên của task. Thuộc tính self.request chứa metadata của lần thực thi hiện tại: task_id, retries, eta, hostname, v.v. Điều này cho phép đưa ra quyết định dựa trên ngữ cảnh thực thi.

### #492. Tùy chọn nào cho phép thiết lập thời gian thực thi tối đa cho một task Celery?
**Mức độ:** `Senior`

Các tùy chọn time_limit và soft_time_limit cho phép kiểm soát thời lượng thực thi. time_limit kết thúc worker nếu task vượt quá thời gian (hard limit). soft_time_limit ném ra ngoại lệ SoftTimeLimitExceeded có thể được bắt để tắt một cách an toàn kèm dọn dẹp.

### #493. Làm thế nào để ngăn việc thực thi đồng thời cùng một task với cùng các đối số?
**Mức độ:** `Senior`

Một lock phân tán qua Redis hoặc result backend cho phép triển khai mẫu singleton task. Trước khi thực thi task, hãy kiểm tra xem có lock nào tồn tại cho tổ hợp task/đối số này không. Các thư viện như celery-singleton hoặc celery-once đơn giản hóa việc triển khai này.

### #494. Cách thực hành tốt nhất để xử lý các giao dịch cơ sở dữ liệu trong các task Celery là gì?
**Mức độ:** `Senior`

Nên không truyền các đối tượng Model của Django vào task, mà chỉ truyền ID của chúng. Sau đó task nên lấy đối tượng mới nhất từ cơ sở dữ liệu. Điều này tránh các vấn đề về serialization, dữ liệu cũ và đảm bảo task làm việc với trạng thái hiện tại của cơ sở dữ liệu.

### #495. Làm thế nào để cấu hình Celery Beat sử dụng cơ sở dữ liệu Django làm nơi lưu trữ schedule?
**Mức độ:** `Senior`

Gói django-celery-beat cho phép lưu trữ schedule trong cơ sở dữ liệu Django thay vì file celerybeat-schedule. Điều này cung cấp giao diện admin để quản lý các task định kỳ một cách động mà không cần khởi động lại Beat, và cho phép lưu trữ bền vững được chia sẻ giữa nhiều instance.

### #496. Chiến lược backoff nào được khuyến nghị cho việc retry các task gọi API bên ngoài?
**Mức độ:** `Senior`

Exponential backoff với jitter được khuyến nghị cho các lệnh gọi API bên ngoài. Nó tăng dần độ trễ giữa các lần retry (1s, 2s, 4s, 8s...) đồng thời thêm biến thiên ngẫu nhiên để ngăn tất cả các worker retry cùng lúc và làm quá tải API (thundering herd problem).

### #497. Làm thế nào để kiểm tra các worker Celery đang hoạt động và các task đang chạy của chúng từ dòng lệnh?
**Mức độ:** `Senior`

Lệnh celery -A project inspect active liệt kê các task hiện đang chạy trên tất cả các worker. Các lệnh con hữu ích khác bao gồm scheduled (task đã lên lịch), reserved (task đang chờ) và stats (thống kê worker). Các lệnh này sử dụng hệ thống điều khiển của Celery.

### #498. Làm thế nào để xử lý đúng cách việc tắt một worker Celery nhằm tránh mất các task đang chạy?
**Mức độ:** `Senior`

Tín hiệu SIGTERM kích hoạt một warm shutdown cho phép các task đang chạy hoàn tất trước khi worker tắt. Tùy chọn acks_late=True trì hoãn việc xác nhận message cho đến khi thực thi thành công, đảm bảo rằng một task bị gián đoạn sẽ được một worker khác thực thi lại.
