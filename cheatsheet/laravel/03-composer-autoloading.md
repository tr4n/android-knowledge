# 03. Composer & Autoloading

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Composer trong hệ sinh thái PHP là gì?
- **#47** (`Junior`) — Tệp nào chứa danh sách dependency của một dự án PHP được quản lý bởi Composer?
- **#48** (`Junior`) — Lệnh Composer nào cài đặt dependency của dự án mà không cập nhật composer.lock?
- **#49** (`Junior`) — Sự khác biệt giữa require và require-dev trong composer.json là gì?
- **#50** (`Junior`) — Vai trò của tệp composer.lock là gì?
- **#51** (`Junior`) — Lệnh nào thêm một dependency mới vào dự án Composer?
- **#52** (`Junior`) — Chuẩn PSR nào định nghĩa các quy tắc autoloading mà Composer sử dụng?
- **#53** (`Junior`) — Làm thế nào để khai báo autoloading PSR-4 trong composer.json để ánh xạ namespace App\ tới thư mục src/?
- **#54** (`Junior`) — Theo semantic versioning, ràng buộc phiên bản ^1.2.3 trong composer.json có nghĩa là gì?
- **#55** (`Junior`) — Lệnh Composer nào cập nhật tất cả dependency lên các phiên bản mới nhất tương thích với các ràng buộc đã định nghĩa?
- **#56** (`Junior`) — Lệnh composer dump-autoload làm gì?
- **#57** (`Junior`) — Sự khác biệt chính giữa composer install và composer update là gì?
- **#58** (`Junior`) — Theo semantic versioning, ràng buộc phiên bản ~1.2.3 trong composer.json có nghĩa là gì?
- **#59** (`Junior`) — Làm thế nào để định nghĩa một script tùy chỉnh trong composer.json chạy sau mỗi lần cài đặt dependency?
- **#60** (`Junior`) — Lệnh Composer nào kiểm tra các lỗ hổng bảo mật đã biết trong dependency?
- **#61** (`Junior`) — Tùy chọn nào của composer install tối ưu hóa autoloader cho production?
- **#62** (`Junior`) — Lệnh composer show --tree làm gì?
- **#63** (`Junior`) — Lệnh nào xóa một dependency khỏi dự án và composer.json?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Composer trong hệ sinh thái PHP là gì?
**Mức độ:** `Junior`

Composer là trình quản lý dependency tiêu chuẩn cho PHP, cho phép khai báo và cài đặt các thư viện mà một dự án phụ thuộc vào. Nó tự động quản lý các phiên bản tương thích và tải các package từ Packagist. Khác với PEAR (trình quản lý cũ), Composer cài đặt dependency theo từng dự án thay vì toàn cục.

### #47. Tệp nào chứa danh sách dependency của một dự án PHP được quản lý bởi Composer?
**Mức độ:** `Junior`

Tệp composer.json là manifest của dự án, khai báo tất cả dependency, các script tùy chỉnh, cấu hình autoloading và metadata của dự án. Tệp này được quản lý phiên bản trong Git và được chỉnh sửa thủ công. composer.lock được tạo tự động và không bao giờ được chỉnh sửa thủ công.

### #48. Lệnh Composer nào cài đặt dependency của dự án mà không cập nhật composer.lock?
**Mức độ:** `Junior`

Lệnh composer install đọc tệp composer.lock (hoặc composer.json nếu thiếu .lock) và cài đặt chính xác các phiên bản được chỉ định, đảm bảo cài đặt giống hệt nhau trên mọi môi trường. Trong production hoặc khi clone một dự án, luôn dùng install để tái tạo môi trường chính xác. Lệnh update nâng cấp các phiên bản và sửa đổi composer.lock.

### #49. Sự khác biệt giữa require và require-dev trong composer.json là gì?
**Mức độ:** `Junior`

Phần require chứa các dependency cần thiết trong production, trong khi require-dev chứa các công cụ phát triển như PHPUnit, PHPStan hoặc Laravel Debugbar. Trong production, cài đặt với --no-dev để loại bỏ các dependency phát triển và giảm kích thước vendor. Điều này cải thiện bảo mật và hiệu năng.

### #50. Vai trò của tệp composer.lock là gì?
**Mức độ:** `Junior`

Tệp composer.lock ghi lại các phiên bản chính xác của tất cả dependency đã cài đặt, bao gồm cả dependency bắc cầu. Nó đảm bảo rằng mọi nhà phát triển và môi trường đều sử dụng đúng các phiên bản giống nhau. Tệp này nên được quản lý phiên bản trong Git cho các dự án ứng dụng, nhưng không cho thư viện. composer install đọc tệp này để cài đặt các phiên bản đã khóa.

### #51. Lệnh nào thêm một dependency mới vào dự án Composer?
**Mức độ:** `Junior`

Lệnh composer require tự động thêm một package vào composer.json, tải phiên bản tương thích và cập nhật composer.lock. Đối với dependency phát triển, dùng composer require --dev. Lệnh này được ưa chuộng hơn việc chỉnh sửa composer.json thủ công vì nó tự động giải quyết các ràng buộc phiên bản và phát hiện xung đột.

### #52. Chuẩn PSR nào định nghĩa các quy tắc autoloading mà Composer sử dụng?
**Mức độ:** `Junior`

Chuẩn PSR-4 định nghĩa ánh xạ giữa namespace và cấu trúc tệp, cho phép Composer tự động tải các class mà không cần require thủ công. Ví dụ, namespace App\Models tương ứng với thư mục app/Models. PSR-0 là chuẩn cũ đã lỗi thời, PSR-1 liên quan đến kiểu mã và PSR-7 bao gồm các interface HTTP.

### #53. Làm thế nào để khai báo autoloading PSR-4 trong composer.json để ánh xạ namespace App\ tới thư mục src/?
**Mức độ:** `Junior`

Trong phần autoload của composer.json, định nghĩa ánh xạ giữa namespace và đường dẫn bằng psr-4. Sau khi chỉnh sửa, chạy composer dump-autoload để tạo lại tệp vendor/autoload.php. Dấu gạch chéo ngược kép trong namespace là bắt buộc trong JSON để escape ký tự. Laravel sử dụng cấu trúc này theo mặc định với App\ được ánh xạ tới app/.

### #54. Theo semantic versioning, ràng buộc phiên bản ^1.2.3 trong composer.json có nghĩa là gì?
**Mức độ:** `Junior`

Ký hiệu caret cho phép các cập nhật tương thích mà không có thay đổi major. ^1.2.3 chấp nhận tất cả các phiên bản >= 1.2.3 và < 2.0.0, cho phép các thay đổi minor và patch. Semantic versioning theo MAJOR.MINOR.PATCH, trong đó MAJOR biểu thị breaking changes, MINOR biểu thị các tính năng mới tương thích ngược và PATCH biểu thị sửa lỗi. Dấu ngã ~ hạn chế hơn.

### #55. Lệnh Composer nào cập nhật tất cả dependency lên các phiên bản mới nhất tương thích với các ràng buộc đã định nghĩa?
**Mức độ:** `Junior`

Lệnh composer update giải quyết các dependency theo các ràng buộc của composer.json và cập nhật composer.lock với các phiên bản mới. Nó tải các package đã cập nhật vào vendor/. Hãy dùng update cẩn thận vì nó có thể gây ra breaking changes nếu các ràng buộc quá lỏng lẻo. Trong production, luôn dùng install để đảm bảo tính ổn định.

### #56. Lệnh composer dump-autoload làm gì?
**Mức độ:** `Junior`

Lệnh này tạo lại các tệp autoloading trong vendor/ mà không tải package. Hãy dùng lệnh này sau khi chỉnh sửa phần autoload của composer.json hoặc thêm các class mới vào các thư mục classmap. Tùy chọn -o hoặc --optimize tạo một classmap được tối ưu cho production bằng cách ánh xạ tất cả các class, cải thiện hiệu năng từ 20 đến 30 phần trăm.

### #57. Sự khác biệt chính giữa composer install và composer update là gì?
**Mức độ:** `Junior`

Lệnh install đọc composer.lock và cài đặt chính xác các phiên bản được chỉ định, đảm bảo khả năng tái tạo. Lệnh update giải quyết các dependency từ composer.json, tải các phiên bản tương thích mới nhất và cập nhật composer.lock. Trong CI/CD và production, chỉ dùng install. Chỉ dùng update trong phát triển cục bộ để nâng cấp dependency.

### #58. Theo semantic versioning, ràng buộc phiên bản ~1.2.3 trong composer.json có nghĩa là gì?
**Mức độ:** `Junior`

Ký hiệu dấu ngã chỉ cho phép các cập nhật patch mà không có thay đổi minor. ~1.2.3 chấp nhận tất cả các phiên bản >= 1.2.3 và < 1.3.0, chỉ cho phép sửa lỗi. Ràng buộc này hạn chế hơn caret và hữu ích để giới hạn rủi ro trong các cập nhật tự động. Để khóa hoàn toàn, dùng 1.2.3 không có ký hiệu.

### #59. Làm thế nào để định nghĩa một script tùy chỉnh trong composer.json chạy sau mỗi lần cài đặt dependency?
**Mức độ:** `Junior`

Phần scripts của composer.json cho phép định nghĩa các hook được thực thi ở các thời điểm khác nhau của vòng đời. Hook post-install-cmd chạy sau composer install. Các script có thể thực thi lệnh shell, gọi các phương thức PHP tĩnh hoặc khởi chạy các công cụ như php artisan cache:clear. Laravel dùng cơ chế này để publish asset sau khi cài đặt.

### #60. Lệnh Composer nào kiểm tra các lỗ hổng bảo mật đã biết trong dependency?
**Mức độ:** `Junior`

Lệnh composer audit phân tích tất cả dependency và kiểm tra các CVE (Common Vulnerabilities and Exposures) đã biết bằng cách tham chiếu cơ sở dữ liệu FriendsOfPHP/security-advisories. Nó hiển thị các package dễ bị tấn công kèm mức độ nghiêm trọng và khuyến nghị cập nhật. Hãy tích hợp lệnh này vào CI/CD để chặn các lần triển khai có lỗ hổng nghiêm trọng.

### #61. Tùy chọn nào của composer install tối ưu hóa autoloader cho production?
**Mức độ:** `Junior`

Tùy chọn --optimize-autoloader (hoặc -o) tạo một classmap của tất cả các class để tăng tốc autoloading bằng cách tránh các lần tra cứu filesystem. Trong production, luôn dùng composer install --no-dev --optimize-autoloader để loại bỏ dependency phát triển và tối ưu hiệu năng. Tối ưu hóa này có thể cải thiện thời gian tải từ 20 đến 30 phần trăm tùy theo kích thước dự án.

### #62. Lệnh composer show --tree làm gì?
**Mức độ:** `Junior`

Lệnh này hiển thị toàn bộ cây dependency cùng các dependency con (dependency bắc cầu), cho phép hiểu vì sao một package được cài đặt và phát hiện xung đột. Dùng composer show tên-package để xem chi tiết một package cụ thể. Lệnh này thiết yếu để gỡ lỗi các vấn đề giải quyết dependency và xác định các phiên bản đã cài đặt.

### #63. Lệnh nào xóa một dependency khỏi dự án và composer.json?
**Mức độ:** `Junior`

Lệnh composer remove xóa package khỏi composer.json, gỡ nó khỏi thư mục vendor/ và cập nhật composer.lock. Lệnh này ngược với composer require và tự động quản lý các dependency mồ côi. Để xóa một dependency phát triển, dùng composer remove --dev tên-package. Luôn kiểm tra rằng việc xóa không làm hỏng dự án bằng cách chạy các bài test.
