# 28. Lệnh Django tùy chỉnh

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#591** (`Senior`) — Tệp lệnh management Django tùy chỉnh nên được đặt ở đâu để được phát hiện tự động?
- **#592** (`Senior`) — Lớp cơ sở nào nên được sử dụng để tạo một lệnh management Django tùy chỉnh?
- **#593** (`Senior`) — Làm thế nào để định nghĩa các đối số vị trí trong một lệnh management Django tùy chỉnh?
- **#594** (`Senior`) — Phương thức nào nên được sử dụng để hiển thị thông báo thành công với màu sắc phù hợp trong một lệnh Django?
- **#595** (`Senior`) — Làm thế nào để báo hiệu một lỗi dừng việc thực thi lệnh Django với mã thoát khác không?
- **#596** (`Senior`) — Làm thế nào để thêm một tùy chọn boolean (flag) vào một lệnh management Django tùy chỉnh?
- **#597** (`Senior`) — Làm thế nào để thực thi một lệnh management Django từ mã Python thay vì từ terminal?
- **#598** (`Senior`) — Làm thế nào để truy cập cài đặt cơ sở dữ liệu trong một lệnh Django để thực hiện các thao tác trực tiếp?
- **#599** (`Senior`) — Thuộc tính lớp nào hiển thị mô tả trong phần trợ giúp của một lệnh Django?
- **#600** (`Senior`) — Làm thế nào để giới hạn việc thực thi lệnh chỉ một tiến trình tại một thời điểm để tránh race condition?
- **#601** (`Senior`) — Làm thế nào để lập lịch thực thi định kỳ một lệnh Django trên máy chủ Linux?
- **#602** (`Senior`) — Lớp cơ sở nào nên dùng để tạo một lệnh yêu cầu một app cụ thể làm đối số?
- **#603** (`Senior`) — Làm thế nào để bắt đầu ra của một lệnh Django khi thực thi qua call_command() trong một bài test?
- **#604** (`Senior`) — Làm thế nào để truy cập các model Django trong một lệnh tùy chỉnh được thực thi trước khi migration được áp dụng?
- **#605** (`Senior`) — Làm thế nào để triển khai một thanh tiến trình trong một lệnh Django xử lý nhiều phần tử?
- **#606** (`Senior`) — Làm thế nào để tạo một lệnh Django hoạt động trên nhiều model một cách nguyên tử với rollback khi có lỗi?
- **#607** (`Senior`) — Làm thế nào để tạo một lệnh Django chấp nhận đầu vào tương tác từ người dùng?
- **#608** (`Senior`) — Làm thế nào để tổ chức một lệnh Django phức tạp với nhiều lệnh con như git hoặc docker?

---

## Câu hỏi & Câu trả lời nhanh

### #591. Tệp lệnh management Django tùy chỉnh nên được đặt ở đâu để được phát hiện tự động?
**Mức độ:** `Senior`

Các lệnh management Django tùy chỉnh phải được đặt trong thư mục management/commands/ của một ứng dụng Django. Thư mục này phải chứa tệp __init__.py trong cả management/ và commands/. Django tự động quét đường dẫn này để khám phá các lệnh có sẵn. Tên tệp Python trở thành tên lệnh có thể thực thi qua manage.py.

### #592. Lớp cơ sở nào nên được sử dụng để tạo một lệnh management Django tùy chỉnh?
**Mức độ:** `Senior`

BaseCommand là lớp cơ sở chuẩn được cung cấp bởi django.core.management.base để tạo các lệnh tùy chỉnh. Nó cung cấp cơ sở hạ tầng cần thiết: phân tích đối số, xử lý màu đầu ra, quản lý lỗi và tích hợp với manage.py. Phương thức handle() phải được triển khai để chứa logic của lệnh.

### #593. Làm thế nào để định nghĩa các đối số vị trí trong một lệnh management Django tùy chỉnh?
**Mức độ:** `Senior`

Phương thức add_arguments() cho phép định nghĩa các đối số của lệnh bằng cách sử dụng parser argparse. Đối với các đối số vị trí, sử dụng parser.add_argument('name') mà không có tiền tố gạch ngang. Bạn có thể chỉ định nargs cho số lượng đối số mong đợi ('+' cho một hoặc nhiều, '*' cho không hoặc nhiều). Các đối số sau đó có thể truy cập qua dictionary options trong handle().

### #594. Phương thức nào nên được sử dụng để hiển thị thông báo thành công với màu sắc phù hợp trong một lệnh Django?
**Mức độ:** `Senior`

self.stdout.write() kết hợp với self.style.SUCCESS() hiển thị thông báo với kiểu thành công (thường là màu xanh lá). Django cung cấp một số kiểu định nghĩa sẵn: SUCCESS, ERROR, WARNING, NOTICE, SQL_FIELD, v.v. Cách tiếp cận này tôn trọng các thiết lập --no-color và --force-color và chuyển hướng đúng tới stdout hoặc stderr tùy theo ngữ cảnh.

### #595. Làm thế nào để báo hiệu một lỗi dừng việc thực thi lệnh Django với mã thoát khác không?
**Mức độ:** `Senior`

CommandError từ django.core.management.base là ngoại lệ chuẩn để báo hiệu lỗi trong một lệnh. Khi được ném ra, Django hiển thị thông báo lỗi với kiểu phù hợp và kết thúc tiến trình với mã thoát 1. Điều này cho phép tích hợp gọn gàng với các script shell và hệ thống CI/CD kiểm tra mã thoát.

### #596. Làm thế nào để thêm một tùy chọn boolean (flag) vào một lệnh management Django tùy chỉnh?
**Mức độ:** `Senior`

Để tạo một tùy chọn boolean, sử dụng parser.add_argument('--option', action='store_true') trong add_arguments(). Hành động 'store_true' làm cho tùy chọn mặc định là False và True nếu flag hiện diện. Bạn cũng có thể dùng 'store_false' cho trường hợp ngược lại. Tùy chọn này sẽ truy cập được qua options['option'] trong phương thức handle().

### #597. Làm thế nào để thực thi một lệnh management Django từ mã Python thay vì từ terminal?
**Mức độ:** `Senior`

Hàm call_command() từ django.core.management cho phép thực thi bất kỳ lệnh Django nào từ mã Python. Nó nhận tên lệnh làm đối số đầu tiên, theo sau là các đối số vị trí và các tùy chọn dưới dạng keyword arguments. Điều này đặc biệt hữu ích trong các bài test, tác vụ Celery, hoặc để xâu chuỗi nhiều lệnh.

### #598. Làm thế nào để truy cập cài đặt cơ sở dữ liệu trong một lệnh Django để thực hiện các thao tác trực tiếp?
**Mức độ:** `Senior`

Tùy chọn --database cho phép chỉ định kết nối cơ sở dữ liệu nào sẽ được sử dụng khi nhiều cơ sở dữ liệu được cấu hình. Trong lệnh, truy cập alias qua options['database'] và sử dụng connections[alias] để lấy kết nối. Theo mặc định, alias 'default' được sử dụng. Điều này cho phép tạo các lệnh hoạt động với cấu hình đa cơ sở dữ liệu.

### #599. Thuộc tính lớp nào hiển thị mô tả trong phần trợ giúp của một lệnh Django?
**Mức độ:** `Senior`

Thuộc tính help là một chuỗi mô tả lệnh. Nó hiển thị khi người dùng chạy 'manage.py help command_name' hoặc 'manage.py command_name --help'. Mô tả này cũng xuất hiện trong danh sách các lệnh có sẵn với 'manage.py help'. Đó là một thực hành tốt khi luôn định nghĩa thuộc tính này để ghi tài liệu cho lệnh.

### #600. Làm thế nào để giới hạn việc thực thi lệnh chỉ một tiến trình tại một thời điểm để tránh race condition?
**Mức độ:** `Senior`

Tệp khóa (lock file) là giải pháp chuẩn để đảm bảo chỉ một phiên bản của lệnh chạy tại một thời điểm. Tạo một tệp tạm thời với fcntl.flock() để khóa độc quyền. Nếu khóa thất bại, điều đó có nghĩa là một phiên bản khác đang chạy. Kỹ thuật này rất cần thiết cho các lệnh đồng bộ hóa hoặc cron job không được chồng chéo.

### #601. Làm thế nào để lập lịch thực thi định kỳ một lệnh Django trên máy chủ Linux?
**Mức độ:** `Senior`

Cron là bộ lập lịch tác vụ chuẩn trên Linux. Cấu hình một mục crontab thực thi lệnh Django thông qua manage.py. Điều quan trọng là chỉ định đường dẫn đầy đủ tới Python và manage.py, và thiết lập các biến môi trường cần thiết (DJANGO_SETTINGS_MODULE). Giải pháp thay thế hiện đại là django-celery-beat để quản lý qua cơ sở dữ liệu.

### #602. Lớp cơ sở nào nên dùng để tạo một lệnh yêu cầu một app cụ thể làm đối số?
**Mức độ:** `Senior`

AppCommand là một lớp con của BaseCommand tự động nhận một hoặc nhiều tên app làm đối số. Phương thức handle_app_config() được gọi cho mỗi ứng dụng được chỉ định. Điều này đơn giản hóa việc tạo các lệnh hoạt động trên các ứng dụng, như migration hoặc sinh mã đặc thù cho app.

### #603. Làm thế nào để bắt đầu ra của một lệnh Django khi thực thi qua call_command() trong một bài test?
**Mức độ:** `Senior`

Truyền một đối tượng StringIO vào đối số stdout của call_command() để bắt đầu ra. Tương tự, bạn có thể bắt stderr. Sau khi thực thi, gọi getvalue() trên đối tượng StringIO để lấy nội dung. Kỹ thuật này rất cần thiết cho việc unit test các lệnh, cho phép xác minh các thông báo đầu ra.

### #604. Làm thế nào để truy cập các model Django trong một lệnh tùy chỉnh được thực thi trước khi migration được áp dụng?
**Mức độ:** `Senior`

Thuộc tính requires_migrations_checks = False vô hiệu hóa việc kiểm tra các migration đang chờ. Mặc định là True, việc kiểm tra này ngăn thực thi nếu các migration chưa được áp dụng. Điều này có thể cần thiết cho các lệnh cài đặt ban đầu hoặc chẩn đoán phải hoạt động ngay cả với cơ sở dữ liệu trống hoặc chưa migration.

### #605. Làm thế nào để triển khai một thanh tiến trình trong một lệnh Django xử lý nhiều phần tử?
**Mức độ:** `Senior`

Django không cung cấp thanh tiến trình tích hợp sẵn, nhưng thư viện tqdm là giải pháp chuẩn. Bạn cũng có thể sử dụng self.stdout.write() với một bộ đếm và '\r' để làm mới dòng. Để tương thích với --no-color, hãy kiểm tra options.get('no_color'). Tùy chọn --verbosity kiểm soát mức độ chi tiết của đầu ra.

### #606. Làm thế nào để tạo một lệnh Django hoạt động trên nhiều model một cách nguyên tử với rollback khi có lỗi?
**Mức độ:** `Senior`

Decorator @transaction.atomic hoặc context manager with transaction.atomic() đảm bảo tất cả các thao tác cơ sở dữ liệu được commit cùng nhau hoặc rollback khi có ngoại lệ. Điều này rất cần thiết cho các lệnh sửa đổi nhiều bảng liên quan. Bạn cũng có thể sử dụng savepoint để kiểm soát giao dịch chi tiết hơn.

### #607. Làm thế nào để tạo một lệnh Django chấp nhận đầu vào tương tác từ người dùng?
**Mức độ:** `Senior`

Hàm input() của Python cho phép yêu cầu đầu vào từ người dùng. Django không cung cấp một sự trừu tượng hóa cụ thể, nhưng tùy chọn --no-input (có sẵn trong một số lệnh tích hợp) cho phép vô hiệu hóa tính tương tác. Để xác nhận, sử dụng một mẫu đơn giản với input() và kiểm tra phản hồi. Các lệnh tương tác không hoạt động trong môi trường tự động.

### #608. Làm thế nào để tổ chức một lệnh Django phức tạp với nhiều lệnh con như git hoặc docker?
**Mức độ:** `Senior`

Đối với các lệnh có lệnh con, sử dụng parser.add_subparsers() trong add_arguments(). Mỗi subparser định nghĩa các đối số riêng và một hàm handler. Phương án thay thế là tạo nhiều lệnh riêng biệt với một tiền tố chung. Django không hỗ trợ lệnh con một cách tự nhiên, do đó áp dụng phương pháp argparse tiêu chuẩn.
