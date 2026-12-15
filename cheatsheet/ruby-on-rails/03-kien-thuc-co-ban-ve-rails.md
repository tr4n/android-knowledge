# 03. Kiến thức cơ bản về Rails

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Trong ngữ cảnh của Rails, từ viết tắt MVC có nghĩa là gì?
- **#47** (`Junior`) — Vai trò chính của Model trong kiến trúc MVC của Rails là gì?
- **#48** (`Junior`) — Nguyên tắc 'Convention over Configuration' trong Rails có nghĩa là gì?
- **#49** (`Junior`) — Theo quy ước của Rails, các tệp controller được lưu trữ ở đâu?
- **#50** (`Junior`) — Thư mục nào chứa các template view trong một ứng dụng Rails?
- **#51** (`Junior`) — Lệnh nào tạo một ứng dụng Rails mới?
- **#52** (`Junior`) — Ba môi trường mặc định trong một ứng dụng Rails là gì?
- **#53** (`Junior`) — Làm thế nào để thiết lập môi trường Rails khi khởi động server?
- **#54** (`Junior`) — Vai trò của file config/routes.rb trong một ứng dụng Rails là gì?
- **#55** (`Junior`) — File nào chứa danh sách các phụ thuộc gem của một ứng dụng Rails?
- **#56** (`Junior`) — Thư mục nào chứa các file cấu hình riêng cho từng môi trường?
- **#57** (`Junior`) — Lệnh nào khởi động console Rails tương tác?
- **#58** (`Junior`) — Vai trò của thư mục app/models trong một ứng dụng Rails là gì?
- **#59** (`Junior`) — Thư mục nào chứa các tệp migration cơ sở dữ liệu?
- **#60** (`Junior`) — Rails liên kết tự động một UsersController với các View của nó như thế nào?
- **#61** (`Junior`) — Vai trò của thư mục public trong một ứng dụng Rails là gì?
- **#62** (`Junior`) — Sự khác biệt chính giữa môi trường development và production là gì?
- **#63** (`Junior`) — Tệp nào định nghĩa cấu hình toàn cục của ứng dụng Rails?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Trong ngữ cảnh của Rails, từ viết tắt MVC có nghĩa là gì?
**Mức độ:** `Junior`

MVC là viết tắt của Model-View-Controller, một mẫu kiến trúc chia ứng dụng thành ba thành phần liên kết với nhau. Model xử lý dữ liệu và logic nghiệp vụ, View hiển thị giao diện người dùng, và Controller điều phối các tương tác giữa hai thành phần còn lại. Sự phân tách này giúp việc bảo trì và kiểm thử mã trở nên dễ dàng hơn.

### #47. Vai trò chính của Model trong kiến trúc MVC của Rails là gì?
**Mức độ:** `Junior`

Trong Rails, Model đại diện cho dữ liệu của ứng dụng và đóng gói logic nghiệp vụ. Model tương tác với cơ sở dữ liệu thông qua ActiveRecord, quản lý việc kiểm tra hợp lệ, các liên kết giữa các thực thể và callbacks. Model chịu trách nhiệm về tính toàn vẹn dữ liệu và các quy tắc nghiệp vụ, độc lập với giao diện người dùng.

### #48. Nguyên tắc 'Convention over Configuration' trong Rails có nghĩa là gì?
**Mức độ:** `Junior`

Convention over Configuration nghĩa là Rails cung cấp các giá trị mặc định hợp lý cho hầu hết các khía cạnh của ứng dụng. Nếu lập trình viên tuân theo các quy ước về đặt tên và cấu trúc, Rails sẽ tự động cấu hình các kết nối giữa models, controllers và views. Điều này giảm mã boilerplate và tăng tốc quá trình phát triển.

### #49. Theo quy ước của Rails, các tệp controller được lưu trữ ở đâu?
**Mức độ:** `Junior`

Các controller của Rails được lưu trữ trong thư mục app/controllers. Quy ước này cho phép Rails tự động tải các lớp controller mà không cần cấu hình rõ ràng. Tệp application_controller.rb cũng có mặt ở đó với vai trò là lớp cha của tất cả các controller trong ứng dụng.

### #50. Thư mục nào chứa các template view trong một ứng dụng Rails?
**Mức độ:** `Junior`

Các template view được lưu trữ trong app/views, được tổ chức theo controller. Ví dụ, các view của UsersController nằm trong app/views/users. Rails sử dụng cấu trúc này để tự động liên kết các action của controller với các template tương ứng, nhờ đó tránh việc cấu hình đường dẫn template một cách rõ ràng.

### #51. Lệnh nào tạo một ứng dụng Rails mới?
**Mức độ:** `Junior`

Lệnh rails new app_name tạo ra cấu trúc hoàn chỉnh của một ứng dụng Rails mới. Nó tạo tất cả các thư mục tiêu chuẩn (app, config, db, v.v.), cài đặt các gem mặc định thông qua Bundler và cấu hình các tệp cơ bản. Các tùy chọn cho phép tùy chỉnh việc tạo, chẳng hạn như --api cho một ứng dụng chỉ dành cho API.

### #52. Ba môi trường mặc định trong một ứng dụng Rails là gì?
**Mức độ:** `Junior`

Rails cung cấp ba môi trường mặc định: development cho việc phát triển cục bộ với tự động tải lại mã, test để chạy các bài kiểm thử tự động với một cơ sở dữ liệu riêng biệt, và production cho ứng dụng đã được triển khai với các tối ưu hóa hiệu năng. Mỗi môi trường có cấu hình riêng trong config/environments.

### #53. Làm thế nào để thiết lập môi trường Rails khi khởi động server?
**Mức độ:** `Junior`

Môi trường Rails được thiết lập thông qua biến môi trường RAILS_ENV. Ví dụ, RAILS_ENV=production rails server khởi động server ở chế độ production. Theo mặc định, khi không có biến này, Rails sử dụng môi trường development. Biến này ảnh hưởng đến việc tải cấu hình, hành vi cache và mức độ logging.

### #54. Vai trò của file config/routes.rb trong một ứng dụng Rails là gì?
**Mức độ:** `Junior`

File config/routes.rb định nghĩa ánh xạ giữa các URL và các action của controller. Nó sử dụng DSL (Domain Specific Language) của Rails để khai báo route một cách dễ đọc. Các route có thể được định nghĩa riêng lẻ bằng get, post, v.v., hoặc theo khối bằng resources để tự động tạo các route RESTful.

### #55. File nào chứa danh sách các phụ thuộc gem của một ứng dụng Rails?
**Mức độ:** `Junior`

Gemfile ở thư mục gốc dự án liệt kê tất cả các phụ thuộc gem của ứng dụng. Bundler sử dụng file này để cài đặt và quản lý các phiên bản gem. Gemfile.lock được tạo tự động và khóa lại các phiên bản chính xác đã cài đặt, đảm bảo khả năng tái lập giữa môi trường development và production.

### #56. Thư mục nào chứa các file cấu hình riêng cho từng môi trường?
**Mức độ:** `Junior`

Thư mục config/environments chứa một file Ruby cho mỗi môi trường (development.rb, test.rb, production.rb). Mỗi file cấu hình các thiết lập riêng như mức độ logging, caching, xử lý lỗi và các tùy chọn hiệu năng. Các file này được tải tự động theo giá trị của RAILS_ENV.

### #57. Lệnh nào khởi động console Rails tương tác?
**Mức độ:** `Junior`

Lệnh rails console (hoặc rails c) khởi động một phiên IRB với ứng dụng Rails đã được nạp. Điều này cho phép tương tác với các models, kiểm thử các truy vấn ActiveRecord và gỡ lỗi ứng dụng. Console nạp môi trường được chỉ định (mặc định là development) và cung cấp quyền truy cập vào tất cả các lớp và module của ứng dụng.

### #58. Vai trò của thư mục app/models trong một ứng dụng Rails là gì?
**Mức độ:** `Junior`

Thư mục app/models chứa các lớp Model đại diện cho các thực thể nghiệp vụ của ứng dụng. Các lớp này thường kế thừa từ ApplicationRecord (kế thừa từ ActiveRecord::Base) và định nghĩa các liên kết, kiểm tra hợp lệ, scope và các phương thức nghiệp vụ. Rails tự động nạp các tệp này thông qua autoloading.

### #59. Thư mục nào chứa các tệp migration cơ sở dữ liệu?
**Mức độ:** `Junior`

Các migration được lưu trong db/migrate với một timestamp làm tiền tố của tên tệp (ví dụ: 20240115120000_create_users.rb). Timestamp này đảm bảo thứ tự thực thi của các migration. Mỗi migration định nghĩa các thay đổi lược đồ theo cách được phiên bản hóa và có thể đảo ngược, giúp việc triển khai và rollback dễ dàng hơn.

### #60. Rails liên kết tự động một UsersController với các View của nó như thế nào?
**Mức độ:** `Junior`

Rails sử dụng quy ước đặt tên để liên kết các controller với các View. Đối với UsersController, Rails tự động tìm các template trong app/views/users. Action index sẽ tìm app/views/users/index.html.erb theo mặc định. Quy ước này giúp tránh việc phải cấu hình tường minh đường dẫn template cho từng action.

### #61. Vai trò của thư mục public trong một ứng dụng Rails là gì?
**Mức độ:** `Junior`

Thư mục public chứa các tệp tĩnh được web server phục vụ trực tiếp mà không qua Rails. Trong đó có các trang lỗi mặc định (404.html, 500.html), tệp robots.txt và các asset đã được biên dịch. Web server (Nginx, Apache) phục vụ trực tiếp các tệp này để tối ưu hiệu năng.

### #62. Sự khác biệt chính giữa môi trường development và production là gì?
**Mức độ:** `Junior`

Ở development, Rails tự động tải lại mã ở mỗi request để thuận tiện cho việc phát triển, hiển thị lỗi chi tiết và tắt phần lớn các tối ưu hóa. Ở production, mã được tải một lần khi khởi động, lỗi được ghi log mà không hiển thị chi tiết, đồng thời caching cùng các tối ưu hóa hiệu năng được bật.

### #63. Tệp nào định nghĩa cấu hình toàn cục của ứng dụng Rails?
**Mức độ:** `Junior`

Tệp config/application.rb chứa lớp chính của ứng dụng và cấu hình toàn cục của nó. Nó kế thừa từ Rails::Application và cấu hình các thiết lập được chia sẻ trên tất cả các môi trường như time_zone, locale mặc định, autoload paths và các thiết lập generator. Tệp này được tải trước các tệp riêng của từng môi trường.
