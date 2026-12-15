# 05. Lưu trữ cục bộ

- **Công nghệ:** Flutter (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Flutter](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#79** (`Junior`) — Nên sử dụng package nào để lưu trữ các cặp khóa-giá trị đơn giản một cách bền vững trong ứng dụng Flutter?
- **#80** (`Junior`) — Làm thế nào để lấy một instance SharedPreferences trong Flutter?
- **#81** (`Junior`) — Có thể lưu trữ những kiểu dữ liệu nào với SharedPreferences?
- **#82** (`Junior`) — Nên sử dụng phương thức nào để lưu một giá trị boolean với SharedPreferences?
- **#83** (`Junior`) — prefs.getString('key') trả về gì nếu khóa không tồn tại trong SharedPreferences?
- **#84** (`Junior`) — Làm thế nào để xóa một khóa cụ thể khỏi SharedPreferences?
- **#85** (`Junior`) — Nên sử dụng package nào để lưu trữ dữ liệu nhạy cảm như token xác thực?
- **#86** (`Junior`) — Làm thế nào để ghi một giá trị với flutter_secure_storage?
- **#87** (`Junior`) — Package nào cho phép lấy đường dẫn đến các thư mục lưu trữ của ứng dụng?
- **#88** (`Junior`) — Sự khác biệt giữa getApplicationDocumentsDirectory() và getTemporaryDirectory() là gì?
- **#89** (`Junior`) — Làm thế nào để ghi văn bản vào một tệp với dart:io?
- **#90** (`Junior`) — Làm thế nào để đọc nội dung của một tệp văn bản với dart:io?
- **#91** (`Junior`) — Làm thế nào để kiểm tra xem một tệp có tồn tại trước khi đọc nó?
- **#92** (`Junior`) — Tại sao không nên lưu trữ mật khẩu hoặc token với SharedPreferences?
- **#93** (`Junior`) — Làm thế nào để xóa tất cả dữ liệu được lưu trong SharedPreferences?
- **#94** (`Junior`) — Phương thức nào của flutter_secure_storage cho phép xóa tất cả dữ liệu được lưu trữ?
- **#95** (`Junior`) — Nên sử dụng thư mục nào để lưu trữ các tệp lớn như hình ảnh đã tải xuống?
- **#96** (`Junior`) — Làm thế nào để tạo một thư mục nếu nó chưa tồn tại trước khi ghi tệp vào đó?
- **#97** (`Junior`) — Làm thế nào để kiểm tra xem một khóa có tồn tại trong SharedPreferences trước khi đọc nó?
- **#98** (`Junior`) — Phương pháp tốt nhất để khởi tạo SharedPreferences trong một ứng dụng Flutter là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #79. Nên sử dụng package nào để lưu trữ các cặp khóa-giá trị đơn giản một cách bền vững trong ứng dụng Flutter?
**Mức độ:** `Junior`

SharedPreferences là package tiêu chuẩn để lưu trữ dữ liệu khóa-giá trị đơn giản một cách bền vững trong Flutter. Nó sử dụng NSUserDefaults trên iOS và SharedPreferences trên Android. Package này lý tưởng cho các tùy chọn người dùng, cài đặt ứng dụng hoặc lượng nhỏ dữ liệu không nhạy cảm.

### #80. Làm thế nào để lấy một instance SharedPreferences trong Flutter?
**Mức độ:** `Junior`

SharedPreferences.getInstance() trả về một Future được resolve thành instance SharedPreferences duy nhất. Phương thức bất đồng bộ này tải các tùy chọn từ bộ nhớ native. Nên gọi phương thức này một lần và tái sử dụng instance để tránh tải nhiều lần.

### #81. Có thể lưu trữ những kiểu dữ liệu nào với SharedPreferences?
**Mức độ:** `Junior`

SharedPreferences chỉ hỗ trợ các kiểu nguyên thủy: int, double, bool, String và List<String>. Để lưu trữ các đối tượng phức tạp, chúng phải được serialize thành JSON String rồi deserialize khi đọc. Hạn chế này là do triển khai native nền tảng trên iOS và Android.

### #82. Nên sử dụng phương thức nào để lưu một giá trị boolean với SharedPreferences?
**Mức độ:** `Junior`

Phương thức setBool(key, value) lưu một giá trị boolean vào SharedPreferences. Giống như tất cả các phương thức ghi của SharedPreferences, nó trả về Future<bool> cho biết thao tác có thành công hay không. Các phương thức tuân theo mẫu setType(): setInt(), setDouble(), setString(), setStringList().

### #83. prefs.getString('key') trả về gì nếu khóa không tồn tại trong SharedPreferences?
**Mức độ:** `Junior`

Các phương thức đọc của SharedPreferences (getString, getInt, getBool, v.v.) trả về null nếu khóa không tồn tại. Do đó, điều quan trọng là xử lý trường hợp này bằng toán tử null-aware (??) hoặc kiểm tra rõ ràng. Ví dụ: prefs.getString('key') ?? 'defaultValue'.

### #84. Làm thế nào để xóa một khóa cụ thể khỏi SharedPreferences?
**Mức độ:** `Junior`

Phương thức remove(key) xóa một khóa cụ thể và giá trị liên quan của nó khỏi SharedPreferences. Nó trả về Future<bool> cho biết thao tác có thành công hay không. Để xóa tất cả dữ liệu, hãy dùng clear() thay thế. Các phương thức này hữu ích khi đăng xuất hoặc đặt lại tùy chọn.

### #85. Nên sử dụng package nào để lưu trữ dữ liệu nhạy cảm như token xác thực?
**Mức độ:** `Junior`

flutter_secure_storage là package được khuyến nghị để lưu trữ dữ liệu nhạy cảm. Nó sử dụng Keychain trên iOS và EncryptedSharedPreferences trên Android. Không giống SharedPreferences lưu dưới dạng văn bản thuần, flutter_secure_storage tự động mã hóa dữ liệu, điều này thiết yếu đối với token, mật khẩu và các thông tin bí mật khác.

### #86. Làm thế nào để ghi một giá trị với flutter_secure_storage?
**Mức độ:** `Junior`

flutter_secure_storage sử dụng phương thức write(key: 'key', value: 'value') để lưu trữ dữ liệu. Không giống SharedPreferences, nó chỉ lưu trữ String. Đối với các kiểu khác, chúng phải được chuyển đổi sang String. Phương thức này là bất đồng bộ và chờ quá trình mã hóa và lưu trữ hoàn tất.

### #87. Package nào cho phép lấy đường dẫn đến các thư mục lưu trữ của ứng dụng?
**Mức độ:** `Junior`

path_provider là package chính thức để truy cập các thư mục lưu trữ của ứng dụng. Nó cung cấp các phương thức như getApplicationDocumentsDirectory(), getTemporaryDirectory() và getApplicationSupportDirectory(). Những đường dẫn này khác nhau tùy nền tảng (iOS/Android) và path_provider xử lý những khác biệt này một cách minh bạch.

### #88. Sự khác biệt giữa getApplicationDocumentsDirectory() và getTemporaryDirectory() là gì?
**Mức độ:** `Junior`

getApplicationDocumentsDirectory() trả về một thư mục bền vững cho các tệp do người dùng tạo cần được lưu. getTemporaryDirectory() trả về một thư mục cho các tệp tạm thời mà hệ thống có thể xóa bất cứ lúc nào. Tài liệu được lưu khi sao lưu, còn tệp tạm thời thì không.

### #89. Làm thế nào để ghi văn bản vào một tệp với dart:io?
**Mức độ:** `Junior`

Phương thức writeAsString() của lớp File ghi nội dung văn bản vào một tệp. Nó trả về Future<File> và tạo tệp nếu chưa tồn tại. Để thêm nội dung mà không ghi đè, hãy dùng tham số mode: FileMode.append. Đối với dữ liệu nhị phân, hãy dùng writeAsBytes() thay thế.

### #90. Làm thế nào để đọc nội dung của một tệp văn bản với dart:io?
**Mức độ:** `Junior`

Phương thức readAsString() của lớp File đọc toàn bộ nội dung của một tệp văn bản và trả về Future<String>. Đối với các tệp lớn, hãy dùng readAsLines() trả về List<String> theo từng dòng, hoặc openRead() cho một luồng. Nếu tệp không tồn tại, ngoại lệ FileSystemException sẽ được ném ra.

### #91. Làm thế nào để kiểm tra xem một tệp có tồn tại trước khi đọc nó?
**Mức độ:** `Junior`

Phương thức exists() của lớp File trả về Future<bool> cho biết tệp có tồn tại hay không. Cũng có existsSync() để kiểm tra đồng bộ. Việc kiểm tra này rất quan trọng để tránh FileSystemException khi đọc các tệp có thể không tồn tại.

### #92. Tại sao không nên lưu trữ mật khẩu hoặc token với SharedPreferences?
**Mức độ:** `Junior`

SharedPreferences lưu trữ dữ liệu dưới dạng văn bản thuần trong tệp XML (Android) hoặc plist (iOS), dễ dàng truy cập trên thiết bị đã root hoặc jailbreak. Đối với dữ liệu nhạy cảm, hãy dùng flutter_secure_storage mã hóa dữ liệu bằng iOS Keychain hoặc Android EncryptedSharedPreferences, cung cấp sự bảo vệ mật mã thích hợp.

### #93. Làm thế nào để xóa tất cả dữ liệu được lưu trong SharedPreferences?
**Mức độ:** `Junior`

Phương thức clear() xóa tất cả các khóa và giá trị khỏi SharedPreferences. Nó trả về Future<bool> cho biết thao tác thành công. Phương thức này hữu ích khi đăng xuất người dùng hoặc đặt lại ứng dụng về trạng thái ban đầu. Để xóa một khóa duy nhất, hãy dùng remove(key).

### #94. Phương thức nào của flutter_secure_storage cho phép xóa tất cả dữ liệu được lưu trữ?
**Mức độ:** `Junior`

Phương thức deleteAll() của FlutterSecureStorage xóa tất cả các mục khỏi bộ nhớ an toàn. Nó là bất đồng bộ và trả về Future<void>. Để xóa một khóa duy nhất, hãy dùng delete(key: 'keyName'). Các phương thức này thiết yếu để triển khai tính năng đăng xuất an toàn.

### #95. Nên sử dụng thư mục nào để lưu trữ các tệp lớn như hình ảnh đã tải xuống?
**Mức độ:** `Junior`

getApplicationSupportDirectory() được khuyến nghị cho các tệp lớn vì thư mục này không được sao lưu tự động khi sao lưu iTunes/iCloud (iOS). Đối với tệp tạm thời hoặc cache, hãy dùng getTemporaryDirectory(). Documents dành cho các tệp do người dùng tạo cần được sao lưu.

### #96. Làm thế nào để tạo một thư mục nếu nó chưa tồn tại trước khi ghi tệp vào đó?
**Mức độ:** `Junior`

Phương thức create() của lớp Directory tạo một thư mục. Tham số recursive: true tạo tất cả các thư mục cha bị thiếu. Nếu không có tham số này, một ngoại lệ được ném ra nếu thư mục cha không tồn tại. Cách tiếp cận này phổ biến trước khi ghi tệp vào các thư mục con.

### #97. Làm thế nào để kiểm tra xem một khóa có tồn tại trong SharedPreferences trước khi đọc nó?
**Mức độ:** `Junior`

Phương thức containsKey(key) trả về một bool cho biết khóa có tồn tại trong SharedPreferences hay không. Đây là phương thức đồng bộ vì dữ liệu đã được tải vào bộ nhớ khi getInstance(). Hoặc, kiểm tra xem giá trị do getString(), getInt(), v.v. trả về có phải là null không.

### #98. Phương pháp tốt nhất để khởi tạo SharedPreferences trong một ứng dụng Flutter là gì?
**Mức độ:** `Junior`

Khởi tạo SharedPreferences trong main() trước runApp() đảm bảo instance sẵn sàng ngay từ khi ứng dụng khởi động. Lưu instance trong một biến toàn cục hoặc một service cho phép tái sử dụng mà không cần gọi getInstance() nhiều lần. Điều này tránh các lệnh gọi bất đồng bộ trong widget và đơn giản hóa việc truy cập tùy chọn.
