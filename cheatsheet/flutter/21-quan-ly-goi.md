# 21. Quản lý gói

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 16
- **Phân bố mức độ:** Junior: 0 | Mid-level: 16 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#404** (`Mid-level`) — Tệp nào chứa cấu hình phụ thuộc trong một dự án Flutter?
- **#405** (`Mid-level`) — Sự khác biệt giữa dependencies và dev_dependencies trong pubspec.yaml là gì?
- **#406** (`Mid-level`) — Ký hiệu ^ trước một phiên bản gói (ví dụ: ^1.2.3) có nghĩa là gì?
- **#407** (`Mid-level`) — Vai trò của tệp pubspec.lock là gì?
- **#408** (`Mid-level`) — Lệnh nào lấy về các phụ thuộc được khai báo trong pubspec.yaml?
- **#409** (`Mid-level`) — Làm thế nào để chỉ định một phụ thuộc Git trong pubspec.yaml?
- **#410** (`Mid-level`) — Phụ thuộc bắc cầu (transitive) trong bối cảnh quản lý gói là gì?
- **#411** (`Mid-level`) — Làm thế nào để buộc sử dụng một phiên bản cụ thể của một phụ thuộc bắc cầu?
- **#412** (`Mid-level`) — Lệnh nào cập nhật các phụ thuộc lên phiên bản tương thích mới nhất của chúng?
- **#413** (`Mid-level`) — Làm thế nào để khai báo một phụ thuộc cục bộ (path) trong pubspec.yaml?
- **#414** (`Mid-level`) — Registry chính thức cho các gói Dart và Flutter là gì?
- **#415** (`Mid-level`) — Lệnh nào kiểm tra các vấn đề tiềm ẩn trước khi xuất bản một gói?
- **#416** (`Mid-level`) — Điểm số trên pub.dev đại diện cho điều gì và những tiêu chí nào ảnh hưởng đến nó?
- **#417** (`Mid-level`) — Làm thế nào để giải quyết xung đột phiên bản giữa hai gói yêu cầu các phiên bản không tương thích của cùng một phụ thuộc?
- **#418** (`Mid-level`) — Lệnh nào hiển thị cây phụ thuộc của một dự án Flutter?
- **#419** (`Mid-level`) — Làm thế nào để tạo và cấu trúc một gói Flutter mới để xuất bản trên pub.dev?

---

## Câu hỏi & Câu trả lời nhanh

### #404. Tệp nào chứa cấu hình phụ thuộc trong một dự án Flutter?
**Mức độ:** `Mid-level`

Tệp pubspec.yaml là tệp cấu hình trung tâm của một dự án Dart/Flutter. Nó chứa tên dự án, phiên bản, dependencies, dev_dependencies, assets và các metadata khác. Tệp này được công cụ pub đọc để phân giải và tải về các gói cần thiết.

### #405. Sự khác biệt giữa dependencies và dev_dependencies trong pubspec.yaml là gì?
**Mức độ:** `Mid-level`

Dependencies là các gói cần thiết để chạy ứng dụng trong môi trường sản xuất, trong khi dev_dependencies chỉ được dùng trong quá trình phát triển (kiểm thử, tạo mã, linting). Dev_dependencies không được đưa vào bản build cuối cùng của ứng dụng, giúp giảm kích thước bundle.

### #406. Ký hiệu ^ trước một phiên bản gói (ví dụ: ^1.2.3) có nghĩa là gì?
**Mức độ:** `Mid-level`

Ký hiệu ^ (caret) biểu thị một ràng buộc phiên bản tương thích theo semantic versioning. Với ^1.2.3, nó cho phép mọi phiên bản >= 1.2.3 và < 2.0.0. Điều này cho phép tự động nhận các bản cập nhật minor và bản vá, đồng thời tránh các thay đổi major có khả năng không tương thích.

### #407. Vai trò của tệp pubspec.lock là gì?
**Mức độ:** `Mid-level`

Tệp pubspec.lock ghi lại các phiên bản chính xác của tất cả các gói đã được phân giải, bao gồm cả các phụ thuộc bắc cầu (transitive). Điều này đảm bảo rằng tất cả thành viên nhóm và các môi trường CI/CD đều sử dụng đúng cùng một phiên bản. Tệp này nên được đưa vào quản lý phiên bản đối với các ứng dụng.

### #408. Lệnh nào lấy về các phụ thuộc được khai báo trong pubspec.yaml?
**Mức độ:** `Mid-level`

Lệnh flutter pub get tải xuống và cài đặt tất cả các phụ thuộc được liệt kê trong pubspec.yaml. Nó tạo hoặc cập nhật tệp pubspec.lock với các phiên bản đã phân giải. Lệnh này được IDE tự động chạy khi mở dự án hoặc sau khi sửa đổi pubspec.yaml.

### #409. Làm thế nào để chỉ định một phụ thuộc Git trong pubspec.yaml?
**Mức độ:** `Mid-level`

Một phụ thuộc Git được khai báo bằng khóa git: theo sau là URL của kho lưu trữ. Bạn có thể chỉ định một ref (nhánh, tag hoặc commit) và một path nếu gói không nằm ở thư mục gốc. Phương pháp này hữu ích để sử dụng các phiên bản chưa xuất bản hoặc các bản fork của các gói hiện có.

### #410. Phụ thuộc bắc cầu (transitive) trong bối cảnh quản lý gói là gì?
**Mức độ:** `Mid-level`

Phụ thuộc bắc cầu là một gói mà một trong các phụ thuộc trực tiếp của dự án phụ thuộc vào. Ví dụ, nếu dự án sử dụng A và A phụ thuộc vào B, thì B là một phụ thuộc bắc cầu. Trình quản lý gói pub tự động phân giải các phụ thuộc này và xử lý các xung đột phiên bản tiềm ẩn.

### #411. Làm thế nào để buộc sử dụng một phiên bản cụ thể của một phụ thuộc bắc cầu?
**Mức độ:** `Mid-level`

Phần dependency_overrides trong pubspec.yaml cho phép buộc sử dụng một phiên bản cụ thể của một gói, ngay cả khi đó là một phụ thuộc bắc cầu. Tính năng này hữu ích để giải quyết các xung đột phiên bản hoặc kiểm thử các bản vá. Tuy nhiên, nó nên được sử dụng cẩn thận vì có thể gây ra sự không tương thích.

### #412. Lệnh nào cập nhật các phụ thuộc lên phiên bản tương thích mới nhất của chúng?
**Mức độ:** `Mid-level`

Lệnh flutter pub upgrade cập nhật tất cả các phụ thuộc lên phiên bản mới nhất tương thích với các ràng buộc được định nghĩa trong pubspec.yaml. Nó tạo lại tệp pubspec.lock. Đối với một phụ thuộc cụ thể, hãy dùng flutter pub upgrade <package_name>.

### #413. Làm thế nào để khai báo một phụ thuộc cục bộ (path) trong pubspec.yaml?
**Mức độ:** `Mid-level`

Một phụ thuộc cục bộ được khai báo bằng khóa path: trỏ đến thư mục của gói. Phương pháp này lý tưởng cho monorepo hoặc phát triển các gói song song. Các thay đổi trong gói cục bộ có sẵn ngay lập tức mà không cần xuất bản hoặc chạy lại flutter pub get.

### #414. Registry chính thức cho các gói Dart và Flutter là gì?
**Mức độ:** `Mid-level`

pub.dev là registry chính thức được Google lưu trữ cho các gói Dart và Flutter. Nó cung cấp một hệ thống chấm điểm dựa trên tài liệu, kiểm thử, mức độ phổ biến và việc bảo trì. Các nhà phát triển có thể xuất bản các gói công khai miễn phí và tìm kiếm trong hàng nghìn gói hiện có.

### #415. Lệnh nào kiểm tra các vấn đề tiềm ẩn trước khi xuất bản một gói?
**Mức độ:** `Mid-level`

Lệnh flutter pub publish --dry-run phân tích gói mà không thực sự xuất bản nó. Nó kiểm tra cấu trúc, pubspec.yaml, tài liệu và báo cáo các cảnh báo cùng lỗi. Đây là một bước thiết yếu trước khi xuất bản để đảm bảo gói đáp ứng các tiêu chuẩn của pub.dev.

### #416. Điểm số trên pub.dev đại diện cho điều gì và những tiêu chí nào ảnh hưởng đến nó?
**Mức độ:** `Mid-level`

Điểm pub.dev (0-140 điểm) đánh giá chất lượng của một gói dựa trên nhiều tiêu chí: tài liệu (README, ví dụ), quy ước Dart (phân tích tĩnh), hỗ trợ nền tảng, việc bảo trì (cập nhật gần đây) và mức độ phổ biến (lượt thích, mức sử dụng). Điểm cao cho thấy một gói được bảo trì tốt và đáng tin cậy.

### #417. Làm thế nào để giải quyết xung đột phiên bản giữa hai gói yêu cầu các phiên bản không tương thích của cùng một phụ thuộc?
**Mức độ:** `Mid-level`

Có nhiều chiến lược: sử dụng dependency_overrides để buộc một phiên bản tương thích, cập nhật các gói lên phiên bản mới hơn có chung các phụ thuộc tương thích, hoặc liên hệ với người bảo trì để nới rộng các ràng buộc phiên bản. Công cụ flutter pub outdated giúp xác định các gói có bản cập nhật sẵn có.

### #418. Lệnh nào hiển thị cây phụ thuộc của một dự án Flutter?
**Mức độ:** `Mid-level`

Lệnh flutter pub deps hiển thị toàn bộ cây phụ thuộc, bao gồm cả phụ thuộc trực tiếp và bắc cầu. Nó hiển thị các phiên bản đã phân giải và giúp hiểu một số phụ thuộc đến từ đâu. Tùy chọn --style=compact hoặc --style=tree thay đổi định dạng hiển thị.

### #419. Làm thế nào để tạo và cấu trúc một gói Flutter mới để xuất bản trên pub.dev?
**Mức độ:** `Mid-level`

Sử dụng lệnh flutter create --template=package <tên> để tạo cấu trúc cơ bản. Gói phải chứa một pubspec.yaml với name, description, version, repository, một README.md được tài liệu hóa, một CHANGELOG.md, một tệp LICENSE và mã trong lib/. Các ví dụ trong example/ và các bài kiểm thử được khuyến nghị để đạt điểm tốt.
