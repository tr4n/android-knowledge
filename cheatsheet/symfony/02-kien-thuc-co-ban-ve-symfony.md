# 02. Kiến thức cơ bản về Symfony

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#21** (`Junior`) — Lệnh nào tạo một dự án Symfony mới với tất cả các phụ thuộc cho ứng dụng web?
- **#22** (`Junior`) — Thư mục nào chứa các controller trong một dự án Symfony 7?
- **#23** (`Junior`) — Bundle trong Symfony là gì?
- **#24** (`Junior`) — Tệp nào chứa danh sách các bundle đang hoạt động trong một dự án Symfony?
- **#25** (`Junior`) — Ba môi trường mặc định trong Symfony là gì?
- **#26** (`Junior`) — File nào định nghĩa biến environment APP_ENV?
- **#27** (`Junior`) — Thư mục nào chứa các template Twig trong một dự án Symfony?
- **#28** (`Junior`) — Lệnh nào khởi động server phát triển của Symfony?
- **#29** (`Junior`) — Vai trò của file public/index.php là gì?
- **#30** (`Junior`) — Làm thế nào để định nghĩa một route bằng attribute của PHP 8 trong một controller?
- **#31** (`Junior`) — Vai trò của Kernel trong Symfony là gì?
- **#32** (`Junior`) — Thư mục nào chứa các file cấu hình riêng cho từng environment?
- **#33** (`Junior`) — Lệnh nào xóa cache của Symfony?
- **#34** (`Junior`) — Thư mục nào chứa các file có thể truy cập công khai (CSS, JS, hình ảnh)?
- **#35** (`Junior`) — Controller nên trả về phản hồi HTML như thế nào?
- **#36** (`Junior`) — Symfony Flex là gì?
- **#37** (`Junior`) — Thư mục nào chứa log của ứng dụng?
- **#38** (`Junior`) — Lệnh nào liệt kê tất cả các route được định nghĩa trong ứng dụng?
- **#39** (`Junior`) — Namespace mặc định cho các lớp trong thư mục src/ là gì?
- **#40** (`Junior`) — Làm thế nào để truy cập một parameter được định nghĩa trong config/services.yaml từ một controller?
- **#41** (`Junior`) — Sự khác biệt giữa Symfony CLI và bin/console là gì?
- **#42** (`Junior`) — Tệp nào cho phép định nghĩa route bằng YAML?
- **#43** (`Junior`) — Làm thế nào để tiêm một service vào controller Symfony?
- **#44** (`Junior`) — Vai trò của tệp config/services.yaml là gì?
- **#45** (`Junior`) — Làm thế nào để tạo một controller mới với Symfony MakerBundle?

---

## Câu hỏi & Câu trả lời nhanh

### #21. Lệnh nào tạo một dự án Symfony mới với tất cả các phụ thuộc cho ứng dụng web?
**Mức độ:** `Junior`

Lệnh symfony new --webapp tạo một dự án Symfony hoàn chỉnh với tất cả các phụ thuộc cần thiết cho ứng dụng web (Twig, Doctrine, Security, v.v.). Biến thể symfony new không có --webapp tạo một dự án tối thiểu. Composer create-project là một lựa chọn thay thế hợp lệ, nhưng symfony new được khuyến nghị vì nó tự động cấu hình các thiết lập tối ưu.

### #22. Thư mục nào chứa các controller trong một dự án Symfony 7?
**Mức độ:** `Junior`

Các controller được đặt trong thư mục src/Controller/ theo cấu trúc tiêu chuẩn của Symfony. Namespace tương ứng là App\Controller. Quy ước này cho phép autowiring tự động và giúp tổ chức mã dễ dàng hơn. Các thư mục khác được đề cập không tồn tại trong cấu trúc Symfony tiêu chuẩn.

### #23. Bundle trong Symfony là gì?
**Mức độ:** `Junior`

Bundle là một gói có thể tái sử dụng, nhóm mã và tài nguyên (controller, template, cấu hình) xoay quanh một tính năng cụ thể. Nó có thể được chia sẻ giữa nhiều dự án Symfony. Các bundle bên thứ ba được cài đặt qua Composer và đăng ký trong config/bundles.php. Trong Symfony hiện đại, bundle chủ yếu được dùng cho các thư viện bên thứ ba.

### #24. Tệp nào chứa danh sách các bundle đang hoạt động trong một dự án Symfony?
**Mức độ:** `Junior`

Tệp config/bundles.php chứa một mảng kết hợp liệt kê tất cả các bundle đang hoạt động và môi trường của chúng. Mỗi bundle được liên kết với một mảng các môi trường (all, dev, prod, test). Tệp này được Symfony Flex tự động cập nhật khi cài đặt các gói.

### #25. Ba môi trường mặc định trong Symfony là gì?
**Mức độ:** `Junior`

Symfony cung cấp ba môi trường mặc định: dev (phát triển với debug toolbar và thông báo lỗi chi tiết), prod (sản xuất với cache được tối ưu hóa và ẩn lỗi) và test (chạy kiểm thử với cấu hình riêng). Môi trường đang hoạt động được xác định bởi biến APP_ENV trong tệp .env.

### #26. File nào định nghĩa biến environment APP_ENV?
**Mức độ:** `Junior`

Biến APP_ENV được định nghĩa trong file .env ở thư mục gốc của dự án. File này chứa các biến environment mặc định. Đối với các giá trị riêng cho từng environment, hãy dùng .env.local (bị Git bỏ qua) hoặc .env.prod. Symfony tự động tải các file này theo thứ tự ưu tiên đã định.

### #27. Thư mục nào chứa các template Twig trong một dự án Symfony?
**Mức độ:** `Junior`

Các template Twig được đặt trong thư mục templates/ ở thư mục gốc của dự án. Thư mục này thường chứa một file base.html.twig làm template cha và các thư mục con được tổ chức theo controller hoặc tính năng. Quy ước đặt tên tuân theo mẫu controller/action.html.twig.

### #28. Lệnh nào khởi động server phát triển của Symfony?
**Mức độ:** `Junior`

Lệnh symfony server:start khởi động server phát triển cục bộ với hỗ trợ TLS tự động và phát hiện cổng. Nó là một phần của Symfony CLI và mang lại hiệu năng tốt hơn php -S. Lệnh thay thế symfony serve là một alias rút gọn. Server tự động phát hiện PHP và cấu hình một environment tối ưu.

### #29. Vai trò của file public/index.php là gì?
**Mức độ:** `Junior`

File public/index.php là front controller của ứng dụng Symfony. Đây là điểm vào duy nhất nhận tất cả request HTTP, khởi tạo Kernel và ủy quyền xử lý. Mẫu này tập trung hóa việc xử lý request và cho phép áp dụng middleware toàn cục. Thư mục public/ là thư mục duy nhất có thể truy cập từ web.

### #30. Làm thế nào để định nghĩa một route bằng attribute của PHP 8 trong một controller?
**Mức độ:** `Junior`

Attribute #[Route('/path', name: 'route_name')] đặt phía trên một phương thức controller định nghĩa một route. Cú pháp PHP 8+ này thay thế các annotation của Doctrine và mang lại sự tích hợp IDE tốt hơn. Tham số name là tùy chọn nhưng được khuyến nghị để tạo URL. Các attribute của route cũng có thể định nghĩa các phương thức HTTP được chấp nhận.

### #31. Vai trò của Kernel trong Symfony là gì?
**Mức độ:** `Junior`

Kernel là phần cốt lõi của ứng dụng Symfony. Nó khởi tạo service container, tải các bundle theo environment và quản lý chu trình request/response. Lớp App\Kernel trong src/Kernel.php kế thừa từ Symfony\Bundle\FrameworkBundle\Kernel. Nó cấu hình ứng dụng và các dependency của nó.

### #32. Thư mục nào chứa các file cấu hình riêng cho từng environment?
**Mức độ:** `Junior`

Thư mục config/packages/ chứa cấu hình mặc định, trong khi config/packages/dev/, config/packages/prod/ và config/packages/test/ chứa các ghi đè riêng cho từng environment. Cách tổ chức này cho phép định nghĩa các hành vi khác nhau theo environment mà không cần lặp lại cấu hình cơ sở.

### #33. Lệnh nào xóa cache của Symfony?
**Mức độ:** `Junior`

Lệnh php bin/console cache:clear xóa cache ứng dụng cho environment hiện tại. Trong production, thêm --env=prod để nhắm đến environment đó. Cache bao gồm service container đã biên dịch, các route và Twig template. Lệnh này cần thiết sau khi thay đổi cấu hình.

### #34. Thư mục nào chứa các file có thể truy cập công khai (CSS, JS, hình ảnh)?
**Mức độ:** `Junior`

Thư mục public/ là document root của web server và chứa các asset có thể truy cập trực tiếp qua HTTP. Các file CSS, JavaScript và hình ảnh được đặt ở đây hoặc trong các thư mục con. Đối với các dự án dùng Webpack Encore, các asset đã biên dịch được đặt trong public/build/.

### #35. Controller nên trả về phản hồi HTML như thế nào?
**Mức độ:** `Junior`

Một controller có thể trả về trực tiếp một đối tượng Response hoặc dùng phương thức render() được kế thừa từ AbstractController để render một Twig template. Phương thức render() nhận đường dẫn template và một mảng biến, sau đó tự động trả về một đối tượng Response với nội dung HTML.

### #36. Symfony Flex là gì?
**Mức độ:** `Junior`

Symfony Flex là một plugin Composer giúp tự động hóa việc cài đặt và cấu hình bundle. Khi một package được cài đặt, Flex thực thi các recipe để thêm cấu hình mặc định, cập nhật bundles.php và tạo các file cần thiết. Các recipe được lưu trữ trong các repository symfony/recipes.

### #37. Thư mục nào chứa log của ứng dụng?
**Mức độ:** `Junior`

Log được lưu trữ trong var/log/ với các file riêng theo từng môi trường (dev.log, prod.log). Thư mục var/ cũng chứa cache. Thư mục này phải cho phép web server ghi vào. Trong môi trường production, nên cấu hình xoay vòng log (log rotation).

### #38. Lệnh nào liệt kê tất cả các route được định nghĩa trong ứng dụng?
**Mức độ:** `Junior`

Lệnh php bin/console debug:router hiển thị tất cả các route cùng với tên, phương thức HTTP, đường dẫn và controller liên quan. Thêm --show-controllers để xem tên đầy đủ của các lớp. Lệnh này rất cần thiết để gỡ lỗi các vấn đề về routing.

### #39. Namespace mặc định cho các lớp trong thư mục src/ là gì?
**Mức độ:** `Junior`

Namespace App\ được ánh xạ tới thư mục src/ thông qua cơ chế autoloading PSR-4 được cấu hình trong composer.json. Do đó, lớp src/Controller/HomeController.php sẽ có namespace App\Controller. Quy ước này là chuẩn trong Symfony và giúp việc autowiring các service trở nên dễ dàng.

### #40. Làm thế nào để truy cập một parameter được định nghĩa trong config/services.yaml từ một controller?
**Mức độ:** `Junior`

Phương thức $this->getParameter('parameter_name') được kế thừa từ AbstractController cho phép truy cập các parameter được định nghĩa trong services.yaml. Ngoài ra, các parameter có thể được inject qua constructor bằng attribute #[Autowire('%parameter_name%')]. Các parameter được định nghĩa dưới khóa parameters: trong services.yaml.

### #41. Sự khác biệt giữa Symfony CLI và bin/console là gì?
**Mức độ:** `Junior`

Symfony CLI (symfony) là một công cụ bên ngoài cung cấp các tính năng hệ thống như máy chủ cục bộ, quản lý TLS và proxy tên miền. bin/console là điểm vào cho các lệnh dành riêng cho ứng dụng (cache:clear, make:controller, doctrine:migrations). Cả hai công cụ đều bổ trợ cho nhau.

### #42. Tệp nào cho phép định nghĩa route bằng YAML?
**Mức độ:** `Junior`

Tệp config/routes.yaml cho phép định nghĩa route bằng YAML như một giải pháp thay thế cho các attribute PHP. Tệp này tự động nhập route của controller thông qua resource và type: attribute. Có thể kết hợp route YAML và attribute trong cùng một dự án tùy theo nhu cầu.

### #43. Làm thế nào để tiêm một service vào controller Symfony?
**Mức độ:** `Junior`

Autowiring cho phép tiêm service thông qua constructor hoặc trực tiếp trong các method action bằng cách gán kiểu cho tham số. Symfony tự động phát hiện service nào cần tiêm nhờ vào type-hint. AbstractController cũng cung cấp các method rút gọn cho các service phổ biến như getDoctrine() hoặc getUser().

### #44. Vai trò của tệp config/services.yaml là gì?
**Mức độ:** `Junior`

Tệp config/services.yaml cấu hình service container: autowiring, autoconfiguration, định nghĩa service tùy chỉnh và tham số. Phần services._defaults định nghĩa các hành vi mặc định. Phần services.App\ cấu hình autoloading cho các service trong thư mục src/.

### #45. Làm thế nào để tạo một controller mới với Symfony MakerBundle?
**Mức độ:** `Junior`

Lệnh php bin/console make:controller ControllerName tạo một controller với một action index và template Twig liên quan. MakerBundle tạo mã boilerplate theo các quy ước của Symfony. Còn có các lệnh make: khác cho entities, forms, tests, v.v.
