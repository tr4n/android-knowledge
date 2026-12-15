# 26. Laravel Packages

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#517** (`Senior`) — Sự khác biệt chính giữa phương thức register() và boot() của một Service Provider là gì?
- **#518** (`Senior`) — Cấu trúc cơ bản được khuyến nghị cho một package Laravel là gì?
- **#519** (`Senior`) — Package discovery hoạt động như thế nào trong Laravel?
- **#520** (`Senior`) — Làm thế nào để một file cấu hình có thể publish được trong một package Laravel?
- **#521** (`Senior`) — Phương thức mergeConfigFrom() trong Service Provider của package dùng để làm gì?
- **#522** (`Senior`) — Làm thế nào để tạo và đăng ký một Facade cho package Laravel?
- **#523** (`Senior`) — Làm thế nào để đăng ký các lệnh Artisan trong package Laravel?
- **#524** (`Senior`) — Sự khác biệt giữa loadMigrationsFrom() và việc publish migration trong một package là gì?
- **#525** (`Senior`) — Làm thế nào để tải các view với một namespace trong package Laravel?
- **#526** (`Senior`) — Làm thế nào để đăng ký các route một cách phù hợp trong package Laravel?
- **#527** (`Senior`) — Làm thế nào để xử lý các bản dịch trong package Laravel?
- **#528** (`Senior`) — Công cụ nào được khuyến nghị để kiểm thử một package Laravel một cách tách biệt?
- **#529** (`Senior`) — Service Provider trì hoãn (deferred) là gì và khi nào nên sử dụng nó?
- **#530** (`Senior`) — Các best practice để đặt tên và đánh phiên bản cho một package Laravel là gì?
- **#531** (`Senior`) — Làm thế nào để định nghĩa và sử dụng contract (interface) trong package Laravel?
- **#532** (`Senior`) — Làm thế nào để đăng ký các event và listener trong package Laravel?
- **#533** (`Senior`) — Làm thế nào để thêm middleware vào package Laravel và làm cho chúng có thể cấu hình được?
- **#534** (`Senior`) — Việc cache cấu hình có thể gây ra những vấn đề gì với các package Laravel?
- **#535** (`Senior`) — Làm thế nào để tắt package discovery cho một package cụ thể trong ứng dụng host?
- **#536** (`Senior`) — Những cân nhắc về bảo mật nào quan trọng khi phát triển một package Laravel?

---

## Câu hỏi & Câu trả lời nhanh

### #517. Sự khác biệt chính giữa phương thức register() và boot() của một Service Provider là gì?
**Mức độ:** `Senior`

Phương thức register() được dùng để bind các service vào IoC container mà không phụ thuộc vào các service khác, vì chúng chưa khả dụng. Phương thức boot() được gọi sau khi tất cả provider đã được đăng ký, cho phép truy cập tất cả service đã đăng ký và cấu hình các tính năng phụ thuộc vào chúng như route, view hoặc event.

### #518. Cấu trúc cơ bản được khuyến nghị cho một package Laravel là gì?
**Mức độ:** `Senior`

Một package Laravel có cấu trúc tốt chứa thư mục src/ cho mã nguồn PHP bao gồm Service Provider, thư mục config/ cho các file cấu hình, một composer.json với metadata và autoload PSR-4, cùng các thư mục tùy chọn cho resource như database/, resources/ và routes/. Cách tổ chức này giúp dễ bảo trì và tuân theo các quy ước của cộng đồng.

### #519. Package discovery hoạt động như thế nào trong Laravel?
**Mức độ:** `Senior`

package discovery sử dụng phần extra.laravel trong composer.json của package để tự động khai báo các provider và alias. Trong quá trình cài đặt qua Composer, Laravel đọc metadata này và tự động đăng ký các service mà không cần chỉnh sửa thủ công config/app.php. Tính năng này đơn giản hóa việc cài đặt package và giảm lỗi cấu hình.

### #520. Làm thế nào để một file cấu hình có thể publish được trong một package Laravel?
**Mức độ:** `Senior`

Để một cấu hình có thể publish, hãy dùng phương thức publishes() trong phương thức boot() của Service Provider, chỉ định đường dẫn nguồn và đích. Tag 'config' cho phép chỉ publish cấu hình thông qua php artisan vendor:publish. Cách tiếp cận này cho phép người dùng tùy chỉnh cấu hình trong khi vẫn giữ các giá trị mặc định của package.

### #521. Phương thức mergeConfigFrom() trong Service Provider của package dùng để làm gì?
**Mức độ:** `Senior`

Phương thức mergeConfigFrom() hợp nhất cấu hình mặc định của package với cấu hình mà người dùng có thể đã publish. Nó nên được gọi trong register() và cho phép người dùng chỉ ghi đè các giá trị cần thiết trong khi vẫn giữ giá trị mặc định của package cho các giá trị khác. Việc hợp nhất đệ quy này hoạt động ở cấp đầu tiên của các mảng cấu hình.

### #522. Làm thế nào để tạo và đăng ký một Facade cho package Laravel?
**Mức độ:** `Senior`

Để tạo một Facade, hãy kế thừa Illuminate\Support\Facades\Facade và triển khai getFacadeAccessor() trả về khóa binding trong container. Service tương ứng phải được bind trong register() của Service Provider. Facade có thể được khai báo trong extra.laravel.aliases của composer.json cho package discovery hoặc thủ công trong config/app.php.

### #523. Làm thế nào để đăng ký các lệnh Artisan trong package Laravel?
**Mức độ:** `Senior`

Các lệnh Artisan trong một package được đăng ký trong phương thức boot() của Service Provider thông qua phương thức commands() kế thừa từ ServiceProvider. Nên kiểm tra xem ứng dụng có chạy ở chế độ console bằng $this->app->runningInConsole() trước khi đăng ký để tránh tải các lệnh trong các request HTTP, qua đó tối ưu hiệu năng.

### #524. Sự khác biệt giữa loadMigrationsFrom() và việc publish migration trong một package là gì?
**Mức độ:** `Senior`

loadMigrationsFrom() tải các migration trực tiếp từ package mà không sao chép, lý tưởng khi người dùng không nên sửa đổi chúng. Việc publish migration bằng publishes() cho phép người dùng tùy chỉnh chúng trong ứng dụng của họ. Đối với package có schema cố định, loadMigrationsFrom() được ưu tiên. Đối với package cần điều chỉnh, việc publish mang lại sự linh hoạt hơn.

### #525. Làm thế nào để tải các view với một namespace trong package Laravel?
**Mức độ:** `Senior`

Phương thức loadViewsFrom() trong boot() tải các view của package với một namespace cụ thể. Sau đó các view có thể được truy cập qua cú pháp package-name::view-name. Cũng có thể cho phép ghi đè bằng cách publish các view sang resources/views/vendor/package-name, vì Laravel tìm trong thư mục này trước khi tìm thư mục của package.

### #526. Làm thế nào để đăng ký các route một cách phù hợp trong package Laravel?
**Mức độ:** `Senior`

Các route của package được tải qua loadRoutesFrom() trong phương thức boot() của Service Provider. Nên áp dụng một tiền tố, một middleware group và một namespace controller thông qua Route::group() để tránh xung đột với ứng dụng host. Các route cũng có thể được làm cho publish được để cho phép người dùng tùy chỉnh hoàn toàn.

### #527. Làm thế nào để xử lý các bản dịch trong package Laravel?
**Mức độ:** `Senior`

Các bản dịch được tải qua loadTranslationsFrom() trong boot() với một namespace cụ thể. Truy cập được thực hiện qua __('package-name::file.key') hoặc trans(). Các file JSON cũng được hỗ trợ qua loadJsonTranslationsFrom(). Việc publish các bản dịch cho phép người dùng tùy chỉnh chúng trong resources/lang/vendor/package-name trong khi vẫn giữ các bản dịch mặc định.

### #528. Công cụ nào được khuyến nghị để kiểm thử một package Laravel một cách tách biệt?
**Mức độ:** `Senior`

Orchestra Testbench cung cấp một môi trường Laravel hoàn chỉnh để kiểm thử package một cách tách biệt. Nó cho phép tải Service Provider của package, cấu hình một cơ sở dữ liệu in-memory, chạy migration và mô phỏng các request HTTP. Package này cung cấp một lớp TestCase cơ sở tự động bootstrap Laravel với các cấu hình tối thiểu cần thiết cho việc kiểm thử.

### #529. Service Provider trì hoãn (deferred) là gì và khi nào nên sử dụng nó?
**Mức độ:** `Senior`

Một Service Provider trì hoãn chỉ được tải khi một trong các service mà nó cung cấp thực sự được resolve từ container. Để khai báo nó, hãy triển khai DeferrableProvider và phương thức provides() trả về các khóa binding. Cách tiếp cận này tối ưu hiệu năng bằng cách tránh tải các service hiếm khi dùng trong mỗi request, lý tưởng cho các tính năng tùy chọn.

### #530. Các best practice để đặt tên và đánh phiên bản cho một package Laravel là gì?
**Mức độ:** `Senior`

Tên package trong composer.json phải tuân theo định dạng vendor/package-name ở dạng kebab-case. Đánh phiên bản theo ngữ nghĩa (SemVer) với MAJOR.MINOR.PATCH được khuyến nghị, trong đó MAJOR biểu thị breaking change, MINOR là các tính năng mới tương thích ngược, và PATCH là sửa lỗi. Các ràng buộc phiên bản Laravel nên được định nghĩa trong require để đảm bảo tính tương thích.

### #531. Làm thế nào để định nghĩa và sử dụng contract (interface) trong package Laravel?
**Mức độ:** `Senior`

Contract định nghĩa một API ổn định mà các triển khai phải tuân theo, giúp dễ thay thế và kiểm thử. Nên đặt các interface trong một namespace Contracts của package và bind interface với triển khai cụ thể trong register() của Service Provider. Điều này cho phép người dùng thay thế triển khai mặc định bằng triển khai của riêng họ thông qua container.

### #532. Làm thế nào để đăng ký các event và listener trong package Laravel?
**Mức độ:** `Senior`

Các event và listener của package được đăng ký qua thuộc tính listen kế thừa từ EventServiceProvider, hoặc trực tiếp trong boot() của Service Provider chính bằng cách dùng Event::listen(). Đối với các package phức tạp, tạo một EventServiceProvider riêng và đăng ký nó trong Service Provider chính là cách tiếp cận có tổ chức hơn. Việc tự động phát hiện listener cũng có thể thực hiện qua các attribute của PHP 8.

### #533. Làm thế nào để thêm middleware vào package Laravel và làm cho chúng có thể cấu hình được?
**Mức độ:** `Senior`

Middleware của package được đăng ký trong boot() qua Router, hoặc dưới dạng middleware toàn cục hoặc dưới dạng middleware có tên với aliasMiddleware(). Để làm cho chúng có thể cấu hình, có thể inject các tham số cấu hình vào constructor của middleware, hoặc tạo một middleware có thể tham số hóa nhận đối số qua chữ ký route. Việc publish một stub cho phép tùy chỉnh hoàn toàn.

### #534. Việc cache cấu hình có thể gây ra những vấn đề gì với các package Laravel?
**Mức độ:** `Senior`

Khi cấu hình được cache qua php artisan config:cache, các closure trong file cấu hình gây ra lỗi vì chúng không thể serialize. Ngoài ra, các lệnh gọi config() trong register() của Service Provider có thể trả về null nếu cache được tạo trước khi đăng ký package. Phải tránh closure và sử dụng mergeConfigFrom() đúng cách để đảm bảo tính tương thích.

### #535. Làm thế nào để tắt package discovery cho một package cụ thể trong ứng dụng host?
**Mức độ:** `Senior`

Để tắt package discovery cho một package cụ thể, hãy thêm tên đầy đủ của nó (vendor/package) vào phần extra.laravel.dont-discover trong composer.json của ứng dụng host. Sử dụng '*' sẽ tắt discovery cho tất cả các package. Tính năng này cho phép kiểm soát chi tiết việc đăng ký provider, hữu ích để thay thế một provider bằng phiên bản tùy chỉnh hoặc để tải có điều kiện.

### #536. Những cân nhắc về bảo mật nào quan trọng khi phát triển một package Laravel?
**Mức độ:** `Senior`

Các package phải xác thực và sanitize tất cả đầu vào của người dùng, tránh thực thi mã động không được kiểm soát và không bao giờ để lộ dữ liệu nhạy cảm trong cấu hình mặc định. Các dependency phải được cập nhật để tránh các lỗ hổng đã biết. Nên sử dụng các cơ chế bảo mật của Laravel như policy, CSRF và tự động escape view thay vì các giải pháp tùy chỉnh.
