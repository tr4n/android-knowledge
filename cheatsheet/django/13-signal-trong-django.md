# 13. Signal trong Django

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#263** (`Mid-level`) — Signal trong Django là gì?
- **#264** (`Mid-level`) — Signal nào được phát ra ngay trước khi một đối tượng được lưu vào cơ sở dữ liệu?
- **#265** (`Mid-level`) — Nên dùng decorator nào để kết nối một hàm receiver với một signal của Django?
- **#266** (`Mid-level`) — Đối số nào của signal post_save cho phép phân biệt giữa việc tạo mới và cập nhật?
- **#267** (`Mid-level`) — Nên đặt code receiver của signal ở đâu trong một ứng dụng Django?
- **#268** (`Mid-level`) — Làm thế nào để lọc một signal sao cho nó chỉ phản ứng với một model cụ thể?
- **#269** (`Mid-level`) — Nên dùng signal nào để chỉ thực thi code sau khi một transaction cơ sở dữ liệu được commit thành công?
- **#270** (`Mid-level`) — Rủi ro chính khi gọi save() trên một instance trong một receiver pre_save là gì?
- **#271** (`Mid-level`) — Làm thế nào để tạo một signal tùy chỉnh trong Django?
- **#272** (`Mid-level`) — Nên dùng phương thức nào để phát một signal tùy chỉnh và lấy phản hồi từ các receiver?
- **#273** (`Mid-level`) — Tại sao các signal pre_delete và post_delete không được kích hoạt khi gọi QuerySet.delete()?
- **#274** (`Mid-level`) — Sự khác biệt giữa send() và send_robust() khi phát một signal là gì?
- **#275** (`Mid-level`) — Khi nào nên ưu tiên ghi đè (override) phương thức save() thay vì dùng signal pre_save?
- **#276** (`Mid-level`) — Signal nào được phát ra khi một mối quan hệ ManyToMany bị thay đổi trên một model?
- **#277** (`Mid-level`) — Làm thế nào để ngắt kết nối một receiver khỏi một signal của Django?
- **#278** (`Mid-level`) — Signal nào của django.contrib.auth được phát ra khi một người dùng đăng nhập thành công?
- **#279** (`Mid-level`) — Làm thế nào để tránh các vấn đề hiệu năng liên quan đến signal trong một ứng dụng Django có lưu lượng cao?
- **#280** (`Mid-level`) — Signal request nào được phát ra sau khi Django xử lý xong một yêu cầu HTTP?

---

## Câu hỏi & Câu trả lời nhanh

### #263. Signal trong Django là gì?
**Mức độ:** `Mid-level`

Signal là một cơ chế cho phép một số phần của ứng dụng được thông báo khi các hành động cụ thể xảy ra ở nơi khác trong framework. Signal giúp tách biệt (decoupling) giữa nơi phát ra sự kiện và các receiver phản ứng với sự kiện đó. Django cung cấp nhiều signal tích hợp như pre_save, post_save, pre_delete và post_delete cho các thao tác trên model.

### #264. Signal nào được phát ra ngay trước khi một đối tượng được lưu vào cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Signal pre_save được phát ra trước khi phương thức save() của một model được thực thi. Nó cho phép thực hiện các thay đổi trên instance trước khi lưu, chẳng hạn như tính toán giá trị dẫn xuất hoặc chuẩn hóa dữ liệu. Signal này hữu ích vì nó được gọi dù đối tượng đang được tạo mới hay cập nhật.

### #265. Nên dùng decorator nào để kết nối một hàm receiver với một signal của Django?
**Mức độ:** `Mid-level`

Decorator @receiver từ django.dispatch cho phép kết nối một hàm với một signal theo cách khai báo. Nó nhận signal cần lắng nghe làm tham số và tùy chọn nhận sender để lọc các nguồn phát. Cách tiếp cận này dễ đọc hơn phương thức connect() và giúp bảo trì code dễ dàng hơn.

### #266. Đối số nào của signal post_save cho phép phân biệt giữa việc tạo mới và cập nhật?
**Mức độ:** `Mid-level`

Đối số created là một giá trị boolean được truyền cho các receiver của signal post_save. Nó là True nếu instance vừa được tạo trong cơ sở dữ liệu (INSERT), và False nếu đó là cập nhật một bản ghi đã tồn tại (UPDATE). Đối số này rất cần thiết để thực hiện các hành động cụ thể chỉ khi một đối tượng được tạo.

### #267. Nên đặt code receiver của signal ở đâu trong một ứng dụng Django?
**Mức độ:** `Mid-level`

Quy ước của Django là đặt các receiver trong tệp signals.py bên trong ứng dụng tương ứng, rồi import chúng trong phương thức ready() của lớp AppConfig trong apps.py. Cách tiếp cận này đảm bảo các receiver được kết nối khi ứng dụng khởi động và tránh vấn đề import vòng (circular import).

### #268. Làm thế nào để lọc một signal sao cho nó chỉ phản ứng với một model cụ thể?
**Mức độ:** `Mid-level`

Tham số sender của decorator @receiver hoặc phương thức connect() cho phép chỉ định model phát signal. Chỉ những signal do model này phát ra mới kích hoạt receiver. Không có tham số này, receiver sẽ được gọi cho tất cả các model, điều này có thể ảnh hưởng đến hiệu năng và gây ra hành vi ngoài ý muốn.

### #269. Nên dùng signal nào để chỉ thực thi code sau khi một transaction cơ sở dữ liệu được commit thành công?
**Mức độ:** `Mid-level`

Hàm transaction.on_commit() cho phép đăng ký một callback chỉ được thực thi sau khi transaction hiện tại được commit. Điều này rất cần thiết cho các hành động phụ thuộc vào việc lưu trữ dữ liệu, như gửi email hoặc thông báo cho các dịch vụ bên ngoài. Nếu transaction thất bại hoặc bị rollback, callback sẽ không bao giờ được thực thi.

### #270. Rủi ro chính khi gọi save() trên một instance trong một receiver pre_save là gì?
**Mức độ:** `Mid-level`

Gọi save() trong một receiver pre_save gây ra đệ quy vô hạn vì mỗi lần gọi save() lại kích hoạt signal pre_save. Để sửa đổi instance trong pre_save, chỉ cần thay đổi các thuộc tính của nó mà không gọi save(), vì việc lưu sẽ được thực hiện tự động sau khi receiver chạy xong.

### #271. Làm thế nào để tạo một signal tùy chỉnh trong Django?
**Mức độ:** `Mid-level`

Một signal tùy chỉnh được tạo bằng cách khởi tạo lớp Signal từ django.dispatch. Instance này sau đó có thể được phát ra bằng phương thức send() và các receiver có thể kết nối đến nó. Signal tùy chỉnh hữu ích để tách biệt các thành phần của ứng dụng và tạo các điểm mở rộng trong code.

### #272. Nên dùng phương thức nào để phát một signal tùy chỉnh và lấy phản hồi từ các receiver?
**Mức độ:** `Mid-level`

Phương thức send() phát signal và trả về một danh sách các tuple (receiver, response) chứa phản hồi từ mỗi receiver được kết nối. Phương thức send_robust() tương tự nhưng bắt các ngoại lệ do receiver ném ra thay vì lan truyền chúng, trả về ngoại lệ trong tuple thay cho phản hồi.

### #273. Tại sao các signal pre_delete và post_delete không được kích hoạt khi gọi QuerySet.delete()?
**Mức độ:** `Mid-level`

QuerySet.delete() thực hiện xóa hàng loạt trực tiếp ở mức SQL vì lý do hiệu năng, không khởi tạo các đối tượng riêng lẻ. Do đó các signal không được phát ra vì chúng cần một instance để được kích hoạt. Để phát signal, hãy lặp qua các đối tượng và gọi delete() trên từng instance riêng lẻ.

### #274. Sự khác biệt giữa send() và send_robust() khi phát một signal là gì?
**Mức độ:** `Mid-level`

Phương thức send() lan truyền các ngoại lệ do receiver ném ra, làm gián đoạn việc thực thi của các receiver tiếp theo. Phương thức send_robust() bắt tất cả ngoại lệ và tiếp tục gọi các receiver khác, trả về ngoại lệ trong tuple kết quả. Nên dùng send_robust() khi các receiver không nên chặn việc thực thi chính.

### #275. Khi nào nên ưu tiên ghi đè (override) phương thức save() thay vì dùng signal pre_save?
**Mức độ:** `Mid-level`

Ghi đè save() được ưu tiên khi logic mang tính đặc thù và nội tại của model, vì nó nằm cùng chỗ với model và rõ ràng hơn. Signal phù hợp cho các hành động xuyên suốt, tách biệt hoặc tùy chọn. Việc ghi đè cũng cho phép kiểm soát tốt hơn thứ tự thực thi và dễ kiểm thử hơn.

### #276. Signal nào được phát ra khi một mối quan hệ ManyToMany bị thay đổi trên một model?
**Mức độ:** `Mid-level`

Signal m2m_changed được phát ra khi các mối quan hệ ManyToMany bị thay đổi (add, remove, clear). Nó cung cấp thông tin chi tiết qua các đối số: action (loại thao tác), pk_set (các khóa chính bị ảnh hưởng), model (model liên quan) và reverse (chiều của quan hệ). Signal này không được kích hoạt bởi pre_save hoặc post_save.

### #277. Làm thế nào để ngắt kết nối một receiver khỏi một signal của Django?
**Mức độ:** `Mid-level`

Phương thức disconnect() của signal cho phép gỡ bỏ một receiver đã được kết nối trước đó. Hãy truyền hàm receiver và tùy chọn truyền sender. Phương thức này hữu ích cho các unit test cần cô lập hành vi, hoặc để tạm thời vô hiệu hóa các receiver trong một số ngữ cảnh thực thi nhất định.

### #278. Signal nào của django.contrib.auth được phát ra khi một người dùng đăng nhập thành công?
**Mức độ:** `Mid-level`

Signal user_logged_in được phát ra bởi django.contrib.auth.signals sau khi xác thực thành công. Nó nhận các đối số là sender (lớp được dùng để xác thực), request và user đã đăng nhập. Các signal user_logged_out và user_login_failed cũng tồn tại cho các trường hợp xác thực khác.

### #279. Làm thế nào để tránh các vấn đề hiệu năng liên quan đến signal trong một ứng dụng Django có lưu lượng cao?
**Mức độ:** `Mid-level`

Các receiver chỉ nên thực thi các thao tác nhẹ và nhanh. Các tác vụ nặng như gửi email hoặc gọi API nên được giao cho các worker bất đồng bộ (Celery, RQ). Luôn chỉ định sender để tránh các lần gọi không cần thiết, và tránh truy vấn cơ sở dữ liệu trong các receiver của những signal được kích hoạt thường xuyên.

### #280. Signal request nào được phát ra sau khi Django xử lý xong một yêu cầu HTTP?
**Mức độ:** `Mid-level`

Signal request_finished từ django.core.signals được phát ra sau khi Django hoàn tất việc xử lý một yêu cầu HTTP và gửi phản hồi. Signal request_started được phát ra ở đầu quá trình xử lý. Các signal này hữu ích cho việc giám sát, ghi log hoặc quản lý kết nối cơ sở dữ liệu.
