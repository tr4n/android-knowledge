# 20. Rails Engines & ứng dụng mô-đun

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#403** (`Senior`) — Rails Engine là gì?
- **#404** (`Senior`) — Lệnh nào được dùng để tạo một Rails Engine mountable mới?
- **#405** (`Senior`) — Sự khác biệt chính giữa engine --mountable và engine --full là gì?
- **#406** (`Senior`) — Làm thế nào để mount một Rails Engine trong file routes.rb của ứng dụng host?
- **#407** (`Senior`) — Mục đích của directive isolate_namespace trong một Rails Engine là gì?
- **#408** (`Senior`) — Làm thế nào một engine có thể truy cập các route của ứng dụng host từ các view của nó?
- **#409** (`Senior`) — Làm thế nào để sao chép các migration từ một engine sang ứng dụng host?
- **#410** (`Senior`) — Làm thế nào để cho phép ứng dụng host trang trí hoặc mở rộng một model của engine?
- **#411** (`Senior`) — Cấu hình chính của một Rails Engine thường nằm trong file nào?
- **#412** (`Senior`) — Làm thế nào một engine có thể thêm các tác vụ Rake của riêng nó vào ứng dụng host?
- **#413** (`Senior`) — Làm thế nào để cấu hình một engine sử dụng models của ứng dụng host thay vì models của chính nó?
- **#414** (`Senior`) — Lợi ích chính của việc sử dụng kiến trúc mô-đun dựa trên engine trong một ứng dụng Rails lớn là gì?
- **#415** (`Senior`) — Làm thế nào để kiểm thử một Rails Engine một cách biệt lập mà không cần ứng dụng host đầy đủ?
- **#416** (`Senior`) — Làm thế nào để xuất bản một Rails Engine dưới dạng gem Ruby?
- **#417** (`Senior`) — Làm thế nào để chia sẻ assets (JavaScript, CSS) từ một engine với ứng dụng host?
- **#418** (`Senior`) — Component-Based Rails Architecture (CBRA) là gì và các engine đóng góp vào nó như thế nào?
- **#419** (`Senior`) — Làm thế nào để quản lý các phụ thuộc giữa nhiều engine trong một ứng dụng modular?
- **#420** (`Senior`) — Làm thế nào một engine có thể định nghĩa các initializer riêng của nó chạy trong quá trình khởi động ứng dụng host?

---

## Câu hỏi & Câu trả lời nhanh

### #403. Rails Engine là gì?
**Mức độ:** `Senior`

Rails Engine là một ứng dụng Rails thu nhỏ có thể được mount bên trong một ứng dụng host. Nó cho phép chia sẻ mã (models, controllers, views, routes) giữa nhiều ứng dụng hoặc tạo các tính năng độc lập và có thể tái sử dụng. Các gem như Devise, Sidekiq Web UI và ActiveAdmin là những ví dụ về engine phổ biến được dùng trong hệ sinh thái Rails.

### #404. Lệnh nào được dùng để tạo một Rails Engine mountable mới?
**Mức độ:** `Senior`

Lệnh rails plugin new với tùy chọn --mountable tạo ra một engine hoàn chỉnh với namespace riêng, routes độc lập và cấu trúc thư mục. Tùy chọn --mountable tạo một engine hoàn toàn độc lập với ứng dụng host, không giống như --full vốn tạo một engine không độc lập chia sẻ namespace của ứng dụng chính.

### #405. Sự khác biệt chính giữa engine --mountable và engine --full là gì?
**Mức độ:** `Senior`

Một engine --mountable hoàn toàn độc lập với namespace (module) riêng, helpers riêng và routes được cô lập dưới một tiền tố có thể cấu hình. Một engine --full chia sẻ namespace của ứng dụng host, điều này có thể gây xung đột tên. Sự cô lập của mountable engine đảm bảo rằng các lớp và routes của engine không làm ô nhiễm namespace của ứng dụng chính.

### #406. Làm thế nào để mount một Rails Engine trong file routes.rb của ứng dụng host?
**Mức độ:** `Senior`

Phương thức mount cho phép tích hợp một engine vào routes của ứng dụng host. Đối số đầu tiên là module của engine (MyEngine::Engine), và tùy chọn at: định nghĩa tiền tố URL mà engine sẽ có thể truy cập. Cách tiếp cận này cho phép mount nhiều engine ở các đường dẫn khác nhau trong cùng một ứng dụng.

### #407. Mục đích của directive isolate_namespace trong một Rails Engine là gì?
**Mức độ:** `Senior`

Directive isolate_namespace đóng gói tất cả các lớp của engine trong một module riêng, tự động thêm tiền tố cho các bảng cơ sở dữ liệu và cô lập helpers. Điều này ngăn ngừa xung đột tên giữa engine và ứng dụng host. Ví dụ, một model User trong engine MyEngine sẽ là MyEngine::User với bảng my_engine_users.

### #408. Làm thế nào một engine có thể truy cập các route của ứng dụng host từ các view của nó?
**Mức độ:** `Senior`

Trong một engine được isolate, các route của engine có thể truy cập trực tiếp, nhưng để truy cập các route của ứng dụng host phải dùng helper main_app. Ví dụ, main_app.root_path trả về đường dẫn gốc của ứng dụng host. Nếu thiếu tiền tố này, engine sẽ tìm route trong namespace của chính nó và phát sinh lỗi.

### #409. Làm thế nào để sao chép các migration từ một engine sang ứng dụng host?
**Mức độ:** `Senior`

Tác vụ Rake rails my_engine:install:migrations sao chép các migration của engine vào thư mục db/migrate của ứng dụng host với một timestamp duy nhất. Điều này cho phép ứng dụng host quản lý các migration trong lịch sử schema của riêng nó. Sau khi sao chép, phải chạy rails db:migrate để áp dụng các thay đổi.

### #410. Làm thế nào để cho phép ứng dụng host trang trí hoặc mở rộng một model của engine?
**Mức độ:** `Senior`

Cách tiếp cận được khuyến nghị là sử dụng ActiveSupport::Concern hoặc class_eval/module prepend trong một initializer của ứng dụng host. Engine cũng có thể cung cấp một cơ chế cấu hình để cho phép mở rộng. Kỹ thuật này cho phép tùy chỉnh hành vi của engine mà không cần sửa mã nguồn của nó, giúp việc cập nhật trong tương lai dễ dàng hơn.

### #411. Cấu hình chính của một Rails Engine thường nằm trong file nào?
**Mức độ:** `Senior`

File lib/my_engine/engine.rb chứa class Engine kế thừa từ Rails::Engine. Đây là nơi cấu hình isolate_namespace, các initializer, các loading hook và các phụ thuộc. File này là điểm vào chính cho việc cấu hình engine và tích hợp nó với ứng dụng host.

### #412. Làm thế nào một engine có thể thêm các tác vụ Rake của riêng nó vào ứng dụng host?
**Mức độ:** `Senior`

Các tác vụ Rake được đặt trong thư mục lib/tasks của engine sẽ được ứng dụng host tự động nạp thông qua cơ chế tải của Rails::Engine. Chúng thường được thêm tiền tố là tên engine để tránh xung đột. Sự tích hợp liền mạch này cho phép engine cung cấp các công cụ bảo trì mà không cần cấu hình thêm.

### #413. Làm thế nào để cấu hình một engine sử dụng models của ứng dụng host thay vì models của chính nó?
**Mức độ:** `Senior`

engine có thể định nghĩa một tùy chọn cấu hình cho phép ứng dụng host chỉ định lớp nào sẽ được sử dụng. Ví dụ, MyEngine.user_class = 'User' trong một initializer. Sau đó engine sử dụng cấu hình này để phân giải lớp một cách động. Cách tiếp cận này tách engine khỏi các triển khai cụ thể và tăng khả năng tái sử dụng của nó.

### #414. Lợi ích chính của việc sử dụng kiến trúc mô-đun dựa trên engine trong một ứng dụng Rails lớn là gì?
**Mức độ:** `Senior`

Kiến trúc mô-đun cho phép chia một ứng dụng nguyên khối thành các thành phần độc lập với ranh giới rõ ràng. Mỗi engine có thể được phát triển, kiểm thử và triển khai riêng biệt bởi các nhóm khác nhau. Sự tách biệt này giúp việc bảo trì dễ dàng hơn, cải thiện khả năng mở rộng về mặt tổ chức và cho phép tái sử dụng tính năng trên nhiều dự án.

### #415. Làm thế nào để kiểm thử một Rails Engine một cách biệt lập mà không cần ứng dụng host đầy đủ?
**Mức độ:** `Senior`

Rails tự động tạo một ứng dụng dummy trong test/dummy (hoặc spec/dummy đối với RSpec) khi tạo một engine. Ứng dụng nhỏ này đóng vai trò host cho việc kiểm thử, cho phép kiểm thử controllers, views và models của engine trong một môi trường Rails đầy đủ nhưng tối thiểu. Nhờ đó, các bài kiểm thử có thể chạy độc lập với bất kỳ ứng dụng thực tế nào.

### #416. Làm thế nào để xuất bản một Rails Engine dưới dạng gem Ruby?
**Mức độ:** `Senior`

Một engine đã được cấu trúc như một gem với tệp .gemspec của nó. Để xuất bản nó, hãy cấu hình gemspec với các siêu dữ liệu phù hợp (tác giả, mô tả, các phụ thuộc), sau đó chạy gem build my_engine.gemspec và gem push my_engine-1.0.0.gem để xuất bản nó trên RubyGems.org. engine cũng có thể được lưu trữ trên một kho Git riêng tư.

### #417. Làm thế nào để chia sẻ assets (JavaScript, CSS) từ một engine với ứng dụng host?
**Mức độ:** `Senior`

Các assets được đặt trong app/assets của engine sẽ tự động khả dụng trong asset pipeline của ứng dụng host. Để đưa chúng vào, ứng dụng host thêm một directive như require my_engine/application vào file manifest của nó. Với Importmap-rails (Rails 7+), các module JavaScript tự động khả dụng thông qua hệ thống pins.

### #418. Component-Based Rails Architecture (CBRA) là gì và các engine đóng góp vào nó như thế nào?
**Mức độ:** `Senior`

CBRA là một cách tiếp cận kiến trúc trong đó một ứng dụng Rails được chia thành nhiều engine nội bộ đại diện cho các lĩnh vực nghiệp vụ riêng biệt. Mỗi engine đóng gói các models, controllers và views của nó, giao tiếp với những engine khác qua các giao diện được định nghĩa rõ ràng. Kiến trúc này giúp việc bảo trì các ứng dụng lớn dễ dàng hơn bằng cách giảm sự kết dính giữa các tính năng.

### #419. Làm thế nào để quản lý các phụ thuộc giữa nhiều engine trong một ứng dụng modular?
**Mức độ:** `Senior`

Các phụ thuộc giữa các engine được khai báo trong file .gemspec của mỗi engine bằng add_dependency. Thứ tự tải được Bundler quản lý. Đối với các phụ thuộc vòng, tốt nhất nên trích xuất mã chung vào một engine dùng chung (core engine). Một thực hành tốt là giảm thiểu các phụ thuộc trực tiếp và sử dụng các giao diện trừu tượng.

### #420. Làm thế nào một engine có thể định nghĩa các initializer riêng của nó chạy trong quá trình khởi động ứng dụng host?
**Mức độ:** `Senior`

Các engine có thể định nghĩa các initializer trong khối cấu hình của lớp Engine bằng phương thức initializer. Các initializer này được tự động thực thi khi khởi động ứng dụng host theo một thứ tự xác định. Tùy chọn before: hoặc after: cho phép kiểm soát thứ tự thực thi so với các initializer khác của ứng dụng.
