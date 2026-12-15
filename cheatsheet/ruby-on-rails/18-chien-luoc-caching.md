# 18. Chiến lược Caching

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#363** (`Mid-level`) — Helper nào của Rails được dùng để cache một fragment của view?
- **#364** (`Mid-level`) — Rails tự động vô hiệu hóa cache của một fragment như thế nào khi một model ActiveRecord được truyền vào helper cache?
- **#365** (`Mid-level`) — Russian doll caching trong Rails là gì?
- **#366** (`Mid-level`) — Nên dùng phương thức nào để cache một giá trị tính toán tốn kém bên ngoài các view?
- **#367** (`Mid-level`) — Cache store nào được khuyến nghị cho một ứng dụng Rails ở môi trường production với nhiều máy chủ?
- **#368** (`Mid-level`) — Làm thế nào để cấu hình cache store trong một ứng dụng Rails?
- **#369** (`Mid-level`) — Tùy chọn nào của helper cache cho phép định nghĩa thời gian hết hạn cho một fragment?
- **#370** (`Mid-level`) — Làm thế nào để buộc một cache key cụ thể hết hạn trong Rails?
- **#371** (`Mid-level`) — Lợi ích chính của việc sử dụng touch: true trong một association belongs_to cho caching là gì?
- **#372** (`Mid-level`) — Làm thế nào để bật caching ở chế độ development trong Rails?
- **#373** (`Mid-level`) — Sự khác biệt giữa Rails.cache.read và Rails.cache.fetch là gì?
- **#374** (`Mid-level`) — Rails sử dụng cache store nào theo mặc định trong production?
- **#375** (`Mid-level`) — Làm thế nào để cache toàn bộ một collection với một cache key duy nhất trong một view?
- **#376** (`Mid-level`) — Tùy chọn nào cho phép thêm namespace vào các cache key để tránh xung đột giữa các module?
- **#377** (`Mid-level`) — Làm thế nào để sử dụng conditional caching trong một view Rails?
- **#378** (`Mid-level`) — Vấn đề gì có thể xảy ra với caching khi triển khai một phiên bản mới của ứng dụng?
- **#379** (`Mid-level`) — Làm thế nào để tối ưu hóa caching của các partial được render dưới dạng collection với cached: true?
- **#380** (`Mid-level`) — Phương thức nào cho phép xóa tất cả các mục cache khớp với một pattern trong Rails với Redis?
- **#381** (`Mid-level`) — Làm thế nào để xử lý cache warming (làm nóng trước) nhằm tránh cache miss sau khi khởi động lại ứng dụng?
- **#382** (`Mid-level`) — Nên áp dụng chiến lược nào để cache nội dung phụ thuộc vào người dùng đã đăng nhập?

---

## Câu hỏi & Câu trả lời nhanh

### #363. Helper nào của Rails được dùng để cache một fragment của view?
**Mức độ:** `Mid-level`

Helper cache dùng để cache một fragment của view bằng cách bọc nội dung trong một block. Rails tự động tạo một cache key dựa trên nội dung của block và các đối số được truyền vào. Điều này tránh việc tạo lại HTML ở mỗi request nếu nội dung không thay đổi.

### #364. Rails tự động vô hiệu hóa cache của một fragment như thế nào khi một model ActiveRecord được truyền vào helper cache?
**Mức độ:** `Mid-level`

Rails sử dụng phương thức cache_key_with_version của model, bao gồm id và updated_at. Khi model bị thay đổi, updated_at tự động thay đổi, tạo ra một cache key mới và vô hiệu hóa mục cũ mà không cần can thiệp thủ công.

### #365. Russian doll caching trong Rails là gì?
**Mức độ:** `Mid-level`

Russian doll caching liên quan đến việc lồng các fragment cache vào trong nhau, giống như búp bê Nga. Ví dụ, một cache collection chứa các cache của từng item riêng lẻ. Khi một item thay đổi, chỉ cache của nó bị vô hiệu hóa, trong khi các item khác vẫn được cache.

### #366. Nên dùng phương thức nào để cache một giá trị tính toán tốn kém bên ngoài các view?
**Mức độ:** `Mid-level`

Rails.cache.fetch lấy một giá trị từ cache hoặc thực thi và lưu nó nếu chưa có. Phương thức này lý tưởng cho low-level caching trong các model, service hoặc controller. Nó nhận một key và một block tính toán giá trị nếu cache rỗng.

### #367. Cache store nào được khuyến nghị cho một ứng dụng Rails ở môi trường production với nhiều máy chủ?
**Mức độ:** `Mid-level`

Redis (qua redis_cache_store) được khuyến nghị cho production nhiều máy chủ vì nó được chia sẻ giữa tất cả các instance. Khác với memory_store vốn cục bộ với từng process, Redis đảm bảo tính nhất quán của cache giữa các máy chủ và lưu giữ dữ liệu qua các lần khởi động lại.

### #368. Làm thế nào để cấu hình cache store trong một ứng dụng Rails?
**Mức độ:** `Mid-level`

Việc cấu hình được thực hiện trong config/environments/production.rb thông qua config.cache_store. Bạn có thể chỉ định store và các tùy chọn của nó như URL Redis, namespace hoặc thời gian hết hạn mặc định. Cấu hình này có thể khác nhau theo từng môi trường (development, test, production).

### #369. Tùy chọn nào của helper cache cho phép định nghĩa thời gian hết hạn cho một fragment?
**Mức độ:** `Mid-level`

Tùy chọn expires_in cho phép định nghĩa khoảng thời gian sau đó cache tự động hết hạn. Ví dụ, expires_in: 1.hour vô hiệu hóa fragment sau một giờ. Điều này hữu ích cho dữ liệu thay đổi định kỳ nhưng các thay đổi không được theo dõi.

### #370. Làm thế nào để buộc một cache key cụ thể hết hạn trong Rails?
**Mức độ:** `Mid-level`

Rails.cache.delete cho phép xóa một mục cache theo key của nó. Phương thức này hữu ích để vô hiệu hóa cache thủ công sau một hành động cụ thể, như cập nhật một record không sử dụng hệ thống vô hiệu hóa tự động dựa trên updated_at.

### #371. Lợi ích chính của việc sử dụng touch: true trong một association belongs_to cho caching là gì?
**Mức độ:** `Mid-level`

Tùy chọn touch: true tự động cập nhật trường updated_at của parent khi child bị thay đổi. Điều này cho phép vô hiệu hóa cache của parent (Russian doll caching) mà không cần can thiệp thủ công. Ví dụ, sửa một Comment sẽ touch Article cha của nó.

### #372. Làm thế nào để bật caching ở chế độ development trong Rails?
**Mức độ:** `Mid-level`

Lệnh rails dev:cache bật hoặc tắt caching trong development bằng cách tạo hoặc xóa tệp tmp/caching-dev.txt. Theo mặc định, caching bị tắt trong development để dễ debug. Lệnh này chuyển đổi trạng thái cache hiện tại.

### #373. Sự khác biệt giữa Rails.cache.read và Rails.cache.fetch là gì?
**Mức độ:** `Mid-level`

Rails.cache.read chỉ trả về giá trị được cache hoặc nil nếu không có, mà không thể tạo ra nó. Rails.cache.fetch nhận một block tính toán và lưu giá trị nếu cache rỗng (mẫu get-or-set). Do đó fetch được ưu tiên cho caching tự động.

### #374. Rails sử dụng cache store nào theo mặc định trong production?
**Mức độ:** `Mid-level`

Theo mặc định, Rails sử dụng file_store trong production, lưu các mục cache trong thư mục tmp/cache. Mặc dù dễ cấu hình, file_store không được khuyến nghị cho các ứng dụng nhiều máy chủ vì cache không được chia sẻ giữa các instance.

### #375. Làm thế nào để cache toàn bộ một collection với một cache key duy nhất trong một view?
**Mức độ:** `Mid-level`

Helper cache với một collection tự động sử dụng một key dựa trên cache_key_with_version của tất cả các phần tử. Ngoài ra, cache_collection_render cho phép render và cache từng phần tử riêng lẻ trong khi tối ưu hóa các truy vấn đọc cache.

### #376. Tùy chọn nào cho phép thêm namespace vào các cache key để tránh xung đột giữa các module?
**Mức độ:** `Mid-level`

Tùy chọn namespace cho phép thêm tiền tố cho tất cả các cache key của một store bằng một giá trị chung. Điều này tránh xung đột giữa các ứng dụng khác nhau dùng chung một máy chủ Redis hoặc giữa các môi trường khác nhau. Ví dụ, namespace: 'myapp_production'.

### #377. Làm thế nào để sử dụng conditional caching trong một view Rails?
**Mức độ:** `Mid-level`

Các helper cache_if và cache_unless cho phép cache một fragment chỉ khi một điều kiện đúng hoặc sai. Ví dụ, cache_if(user.admin?, @article) chỉ cache cho admin. Điều này tránh cache nội dung được cá nhân hóa theo người dùng.

### #378. Vấn đề gì có thể xảy ra với caching khi triển khai một phiên bản mới của ứng dụng?
**Mức độ:** `Mid-level`

Các mục cache cũ có thể chứa HTML hoặc dữ liệu không tương thích với code mới. Để tránh điều này, nên sử dụng config.active_support.cache_format_version hoặc thêm số phiên bản vào các cache key để buộc chúng bị vô hiệu hóa trong quá trình triển khai.

### #379. Làm thế nào để tối ưu hóa caching của các partial được render dưới dạng collection với cached: true?
**Mức độ:** `Mid-level`

Tùy chọn cached: true trong render collection cho phép Rails thực hiện một truy vấn multi-read duy nhất tới cache store thay vì một truy vấn cho mỗi phần tử. Rails lấy tất cả các hit cùng một lúc, sau đó chỉ render các phần tử bị thiếu, cải thiện đáng kể hiệu năng.

### #380. Phương thức nào cho phép xóa tất cả các mục cache khớp với một pattern trong Rails với Redis?
**Mức độ:** `Mid-level`

Rails.cache.delete_matched cho phép xóa tất cả các mục có key khớp với một pattern glob. Ví dụ, delete_matched('posts/*') xóa tất cả cache của posts. Phương thức này chỉ khả dụng với một số store nhất định như Redis hoặc file_store.

### #381. Làm thế nào để xử lý cache warming (làm nóng trước) nhằm tránh cache miss sau khi khởi động lại ứng dụng?
**Mức độ:** `Mid-level`

Cache warming bao gồm việc nạp trước cache với dữ liệu được truy cập thường xuyên khi khởi động hoặc thông qua một job định kỳ. Bạn có thể dùng một job Sidekiq lặp qua các tài nguyên phổ biến và gọi Rails.cache.fetch cho từng cái, từ đó tránh các truy vấn chậm cho những người dùng đầu tiên.

### #382. Nên áp dụng chiến lược nào để cache nội dung phụ thuộc vào người dùng đã đăng nhập?
**Mức độ:** `Mid-level`

Đối với nội dung được cá nhân hóa, hãy đưa định danh người dùng vào cache key hoặc sử dụng cache_if để tắt caching khi nội dung được cá nhân hóa. Một cách thay thế là tách nội dung tĩnh (có thể cache) khỏi nội dung động (được chèn qua JavaScript hoặc Turbo Streams).
