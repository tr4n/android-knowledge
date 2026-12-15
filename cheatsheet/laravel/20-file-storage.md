# 20. File Storage

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#393** (`Mid-level`) — File cấu hình Laravel nào định nghĩa các disk lưu trữ file?
- **#394** (`Mid-level`) — Method nào cho phép lưu nội dung trực tiếp vào một file với Laravel Storage?
- **#395** (`Mid-level`) — Disk Laravel nào lưu trữ các file có thể truy cập công khai qua URL?
- **#396** (`Mid-level`) — Method nào kiểm tra xem một file có tồn tại trong hệ thống lưu trữ hay không?
- **#397** (`Mid-level`) — Lệnh Artisan nào tạo liên kết tượng trưng cho disk public?
- **#398** (`Mid-level`) — Method nào lấy nội dung thô của một file dưới dạng string?
- **#399** (`Mid-level`) — Trong trường hợp nào nên dùng Storage::disk('s3') thay vì disk local mặc định?
- **#400** (`Mid-level`) — Sự khác biệt giữa put() và putFile() trong Laravel Storage là gì?
- **#401** (`Mid-level`) — Làm thế nào để lấy URL công khai của một file được lưu trên disk public?
- **#402** (`Mid-level`) — Method nào cho phép sao chép một file từ disk này sang disk khác?
- **#403** (`Mid-level`) — Tham số visibility nào làm cho một file S3 có thể truy cập công khai mà không cần xác thực?
- **#404** (`Mid-level`) — Làm thế nào để xóa nhiều file trong một thao tác duy nhất với Laravel Storage?
- **#405** (`Mid-level`) — Method nào liệt kê tất cả các file trong một thư mục một cách đệ quy?
- **#406** (`Mid-level`) — Làm thế nào để lấy kích thước file tính bằng byte với Laravel Storage?
- **#407** (`Mid-level`) — Làm thế nào để bảo mật quyền truy cập các file riêng tư được lưu trên S3 bằng URL tạm thời?
- **#408** (`Mid-level`) — Cách tiếp cận nào tối ưu hóa việc tải xuống file lớn mà không làm đầy bộ nhớ PHP?
- **#409** (`Mid-level`) — Làm thế nào để thay đổi visibility của một file hiện có từ private sang public trên S3?
- **#410** (`Mid-level`) — Chiến lược nào tránh xung đột tên khi upload đồng thời các file trùng tên?

---

## Câu hỏi & Câu trả lời nhanh

### #393. File cấu hình Laravel nào định nghĩa các disk lưu trữ file?
**Mức độ:** `Mid-level`

File config/filesystems.php tập trung toàn bộ cấu hình hệ thống lưu trữ trong Laravel. Nó định nghĩa các disk khả dụng (local, public, s3), driver tương ứng của chúng và các tham số cụ thể như thư mục gốc, khả năng hiển thị mặc định hoặc thông tin xác thực cloud. Việc tập trung hóa này cho phép dễ dàng chuyển đổi giữa các backend lưu trữ khác nhau mà không cần sửa đổi code nghiệp vụ.

### #394. Method nào cho phép lưu nội dung trực tiếp vào một file với Laravel Storage?
**Mức độ:** `Mid-level`

Method Storage::put() nhận một đường dẫn và nội dung (string hoặc resource) để tạo hoặc ghi đè một file. Nó trả về một boolean cho biết thao tác thành công hay không. Method này lý tưởng để lưu nội dung được tạo động như export CSV, báo cáo JSON, hoặc nội dung tải xuống qua API. Đối với upload form với UploadedFile, putFile() hoặc putFileAs() phù hợp hơn.

### #395. Disk Laravel nào lưu trữ các file có thể truy cập công khai qua URL?
**Mức độ:** `Mid-level`

Disk public lưu trữ file trong storage/app/public và sử dụng một liên kết tượng trưng tới public/storage để làm cho chúng có thể truy cập qua HTTP. Lệnh php artisan storage:link tạo ra liên kết tượng trưng này. Disk này được cấu hình với visibility public theo mặc định, cho phép truy cập file trực tiếp qua các URL như /storage/avatars/user.jpg. Nó phù hợp với các asset của người dùng như avatar, ảnh hồ sơ hoặc tài liệu công khai.

### #396. Method nào kiểm tra xem một file có tồn tại trong hệ thống lưu trữ hay không?
**Mức độ:** `Mid-level`

Method Storage::exists() trả về boolean true nếu file tồn tại, false nếu không. Nó cần thiết trước khi thử thao tác đọc hoặc xóa để tránh ngoại lệ. Việc kiểm tra này đặc biệt quan trọng trong các workflow upload nơi cần phát hiện bản trùng lặp, hoặc trước khi phục vụ các file tải xuống để trả về lỗi 404 phù hợp nếu file bị thiếu.

### #397. Lệnh Artisan nào tạo liên kết tượng trưng cho disk public?
**Mức độ:** `Mid-level`

Lệnh php artisan storage:link tạo một liên kết tượng trưng từ public/storage tới storage/app/public. Liên kết này cần thiết để các file của disk public có thể truy cập qua HTTP. Nếu không có liên kết này, các URL như /storage/images/photo.jpg sẽ trả về lỗi 404. Lệnh này phải được chạy sau mỗi lần triển khai lên một server hoặc môi trường mới.

### #398. Method nào lấy nội dung thô của một file dưới dạng string?
**Mức độ:** `Mid-level`

Method Storage::get() tải toàn bộ file vào bộ nhớ và trả về nội dung của nó dưới dạng string. Nó phù hợp với các file nhỏ đến trung bình (tối đa vài MB) như cấu hình JSON, template hoặc export CSV. Đối với file lớn (video, archive), nên ưu tiên Storage::readStream() trả về một resource stream để tránh làm đầy bộ nhớ.

### #399. Trong trường hợp nào nên dùng Storage::disk('s3') thay vì disk local mặc định?
**Mức độ:** `Mid-level`

Disk S3 được khuyến nghị cho các ứng dụng có khả năng mở rộng cần lưu trữ phân tán, tính sẵn sàng cao và tách biệt hạ tầng/lưu trữ. Nó cho phép chia sẻ file giữa nhiều web server mà không cần đồng bộ, cung cấp độ bền 99,999999999% và giảm tải cho các server ứng dụng. Các trường hợp sử dụng bao gồm upload của người dùng trong production, backup tự động, hoặc các ứng dụng serverless nơi filesystem cục bộ chỉ tồn tại tạm thời.

### #400. Sự khác biệt giữa put() và putFile() trong Laravel Storage là gì?
**Mức độ:** `Mid-level`

Storage::put() nhận nội dung thô (string hoặc stream) và yêu cầu chỉ định tên file đầy đủ. Storage::putFile() được thiết kế cho các đối tượng UploadedFile từ form, tự động tạo một tên duy nhất dựa trên hash của nội dung và trả về tên được tạo đó. Method putFileAs() kết hợp cả hai cách tiếp cận bằng cách nhận UploadedFile nhưng cho phép chỉ định tên tùy chỉnh. Dùng putFile() tránh xung đột tên và đơn giản hóa việc quản lý upload của người dùng.

### #401. Làm thế nào để lấy URL công khai của một file được lưu trên disk public?
**Mức độ:** `Mid-level`

Method Storage::url() tạo URL đầy đủ của một file bằng cách thêm tiền tố là URL của ứng dụng vào đường dẫn. Đối với disk public, nó trả về một URL như http://example.com/storage/avatars/user.jpg trỏ tới liên kết tượng trưng public/storage. Method này cũng hoạt động với S3, nơi nó tạo URL của bucket. Đối với URL bảo mật tạm thời (file riêng tư), phải dùng temporaryUrl() để tạo signed URL có thời gian hết hạn.

### #402. Method nào cho phép sao chép một file từ disk này sang disk khác?
**Mức độ:** `Mid-level`

Sự kết hợp Storage::disk('source')->readStream() và Storage::disk('destination')->writeStream() truyền file giữa các disk một cách hiệu quả mà không cần tải toàn bộ nội dung vào bộ nhớ. Cách tiếp cận streaming này là không thể thiếu đối với file lớn (video, backup) khi di chuyển giữa local và S3, hoặc giữa các bucket cloud khác nhau. Một giải pháp đơn giản hơn nhưng giới hạn cho file nhỏ là dùng get() rồi put().

### #403. Tham số visibility nào làm cho một file S3 có thể truy cập công khai mà không cần xác thực?
**Mức độ:** `Mid-level`

Tham số visibility với giá trị public cấu hình ACL của S3 để cho phép đọc file ẩn danh. Nó có thể được đặt toàn cục trong config/filesystems.php hoặc khi upload qua Storage::put('path', $content, 'public'). Tùy chọn này phù hợp với hình ảnh công khai, asset tĩnh hoặc file tải xuống không hạn chế. Đối với file nhạy cảm (tài liệu người dùng, hóa đơn), dùng visibility private và tạo signed URL tạm thời với temporaryUrl().

### #404. Làm thế nào để xóa nhiều file trong một thao tác duy nhất với Laravel Storage?
**Mức độ:** `Mid-level`

Method Storage::delete() nhận một mảng các đường dẫn để xóa nhiều file một cách nguyên tử. Nó trả về một boolean cho biết thành công tổng thể của thao tác. Cách tiếp cận này hiệu quả hơn việc gọi delete() riêng lẻ trong vòng lặp, đặc biệt trên S3 nơi mỗi lần gọi tạo ra một request HTTP. Lưu ý, việc xóa là không thể đảo ngược và không ném ngoại lệ nếu file không tồn tại, vì vậy hãy kiểm tra bằng exists() nếu cần.

### #405. Method nào liệt kê tất cả các file trong một thư mục một cách đệ quy?
**Mức độ:** `Mid-level`

Method Storage::allFiles() duyệt đệ quy tất cả các thư mục con và trả về một mảng phẳng chứa đường dẫn đầy đủ của tất cả các file được tìm thấy. Nó hữu ích để lập chỉ mục một thư mục upload, tạo sitemap file, hoặc chuẩn bị các thao tác hàng loạt (di chuyển, dọn dẹp). Để chỉ liệt kê các file cấp đầu tiên mà không đệ quy, dùng Storage::files(). Để bao gồm các thư mục, dùng allDirectories() hoặc directories().

### #406. Làm thế nào để lấy kích thước file tính bằng byte với Laravel Storage?
**Mức độ:** `Mid-level`

Method Storage::size() trả về kích thước file tính bằng byte dưới dạng số nguyên. Nó truy vấn metadata của filesystem mà không tải nội dung vào bộ nhớ, giúp nó hiệu quả ngay cả với file lớn. Thông tin này hữu ích để hiển thị kích thước dễ đọc (chuyển sang KB/MB), xác thực giới hạn upload, hoặc tính toán không gian lưu trữ tiêu thụ trên mỗi người dùng. Đối với S3, method này tạo một request HEAD được tính vào hạn mức API.

### #407. Làm thế nào để bảo mật quyền truy cập các file riêng tư được lưu trên S3 bằng URL tạm thời?
**Mức độ:** `Mid-level`

Method Storage::temporaryUrl() tạo một signed URL với thời gian hết hạn giới hạn (vài phút đến vài giờ). URL này chứa một chữ ký mật mã dựa trên credentials của AWS, ngăn chặn mọi sự sửa đổi hoặc tái sử dụng sau khi hết hạn. Cơ chế này là không thể thiếu để phục vụ các file riêng tư (hóa đơn, tài liệu mật) mà không để lộ credentials của S3 hoặc làm cho file trở nên công khai. Thời gian hết hạn được định nghĩa qua Carbon::now()->addMinutes(30) chẳng hạn.

### #408. Cách tiếp cận nào tối ưu hóa việc tải xuống file lớn mà không làm đầy bộ nhớ PHP?
**Mức độ:** `Mid-level`

Method Storage::download() hoặc response()->streamDownload() gửi file theo từng chunk (khối) đến client mà không tải toàn bộ vào bộ nhớ PHP. Điều này cho phép phục vụ các file nhiều GB ngay cả với memory_limit 128M. Streaming là không thể thiếu đối với video, ISO, backup lớn. Giải pháp thay thế: Storage::readStream() kết hợp với fpassthru() để kiểm soát thủ công. Tuyệt đối tránh Storage::get() vì nó tải mọi thứ vào RAM và gây ra lỗi Allowed memory exhausted.

### #409. Làm thế nào để thay đổi visibility của một file hiện có từ private sang public trên S3?
**Mức độ:** `Mid-level`

Method Storage::setVisibility() sửa đổi ACL (Access Control Lists) của một file đã được lưu mà không cần ghi lại hoàn toàn. Nó gửi một request PutObjectAcl đến S3 để chỉ thay đổi quyền. Thao tác này hữu ích trong các workflow nơi một file chuyển từ bản nháp riêng tư sang xuất bản công khai, hoặc ngược lại khi lưu trữ nội dung nhạy cảm. Để kiểm tra visibility hiện tại, dùng Storage::getVisibility() trả về public hoặc private.

### #410. Chiến lược nào tránh xung đột tên khi upload đồng thời các file trùng tên?
**Mức độ:** `Mid-level`

Dùng Storage::putFile() tự động tạo một tên duy nhất dựa trên hash SHA1 của nội dung đảm bảo tính duy nhất ngay cả khi upload đồng thời. Cách tiếp cận này có tính xác định (cùng nội dung = cùng tên) cho phép khử trùng lặp tự động. Giải pháp thay thế: Storage::putFileAs() với Str::uuid() hoặc timestamp để kiểm soát thủ công. Tránh dùng tên gốc mà không biến đổi vì hai người dùng có thể upload photo.jpg đồng thời, gây ra việc ghi đè không thể đoán trước.
