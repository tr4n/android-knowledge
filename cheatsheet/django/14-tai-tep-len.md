# 14. Tải tệp lên

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#281** (`Mid-level`) — Nên dùng trường Django nào để lưu trữ một tệp được tải lên thuộc bất kỳ loại nào?
- **#282** (`Mid-level`) — Sự khác biệt chính giữa FileField và ImageField là gì?
- **#283** (`Mid-level`) — Tham số nào trong settings.py xác định thư mục cơ sở cho các tệp được tải lên?
- **#284** (`Mid-level`) — Thuộc tính form HTML nào là bắt buộc để cho phép tải tệp lên?
- **#285** (`Mid-level`) — Làm thế nào để truy cập các tệp được tải lên trong một view Django?
- **#286** (`Mid-level`) — Vai trò của tham số upload_to trong FileField là gì?
- **#287** (`Mid-level`) — Làm thế nào để cấu hình upload_to nhằm tổ chức tệp theo người dùng và ngày tháng?
- **#288** (`Mid-level`) — Thư viện Python nào là bắt buộc để sử dụng ImageField?
- **#289** (`Mid-level`) — Làm thế nào để hạn chế các loại tệp được chấp nhận khi tải lên?
- **#290** (`Mid-level`) — Tham số nào trong settings.py cấu hình kích thước tối đa của một tệp được tải lên?
- **#291** (`Mid-level`) — Làm thế nào để phục vụ các tệp media trong môi trường phát triển với Django?
- **#292** (`Mid-level`) — Storage backend mặc định của Django cho các tệp là gì?
- **#293** (`Mid-level`) — Làm thế nào để cấu hình một storage backend tùy chỉnh cho Amazon S3?
- **#294** (`Mid-level`) — Làm thế nào để lấy URL công khai của một tệp được lưu trong FileField?
- **#295** (`Mid-level`) — Theo mặc định, điều gì xảy ra khi xóa một instance có FileField?
- **#296** (`Mid-level`) — Làm thế nào để triển khai việc tải lên tệp lớn theo từng chunk?
- **#297** (`Mid-level`) — Phương pháp tốt nhất để phục vụ các tệp media trong môi trường production là gì?
- **#298** (`Mid-level`) — Làm thế nào để bảo mật việc tải tệp lên chống lại các cuộc tấn công độc hại?
- **#299** (`Mid-level`) — Làm thế nào để bật việc tải tệp lên trong Django REST Framework?
- **#300** (`Mid-level`) — Làm thế nào để tạo presigned URL cho việc tải trực tiếp lên S3 từ trình duyệt?

---

## Câu hỏi & Câu trả lời nhanh

### #281. Nên dùng trường Django nào để lưu trữ một tệp được tải lên thuộc bất kỳ loại nào?
**Mức độ:** `Mid-level`

FileField là trường tiêu chuẩn để lưu trữ bất kỳ loại tệp nào trong Django. Nó tự động xử lý việc lưu trữ trên hệ thống tệp và lưu đường dẫn tương đối vào cơ sở dữ liệu. Trường này yêu cầu cấu hình MEDIA_ROOT để xác định thư mục lưu trữ vật lý.

### #282. Sự khác biệt chính giữa FileField và ImageField là gì?
**Mức độ:** `Mid-level`

ImageField kế thừa từ FileField và bổ sung xác thực tự động để đảm bảo tệp được tải lên là một hình ảnh hợp lệ. Nó kiểm tra header của tệp và có thể trích xuất kích thước hình ảnh thông qua các thuộc tính width và height. Nó cần thư viện Pillow để hoạt động.

### #283. Tham số nào trong settings.py xác định thư mục cơ sở cho các tệp được tải lên?
**Mức độ:** `Mid-level`

MEDIA_ROOT xác định đường dẫn tuyệt đối đến thư mục nơi Django lưu trữ các tệp do người dùng tải lên. Tham số này phải trỏ đến một thư mục mà ứng dụng có quyền ghi. MEDIA_URL xác định URL công khai để truy cập các tệp này.

### #284. Thuộc tính form HTML nào là bắt buộc để cho phép tải tệp lên?
**Mức độ:** `Mid-level`

Thuộc tính enctype="multipart/form-data" yêu cầu trình duyệt mã hóa form theo cách truyền các tệp nhị phân. Không có thuộc tính này, form chỉ gửi tên tệp dưới dạng văn bản. Django sẽ không nhận được nội dung tệp nếu thiếu cấu hình này.

### #285. Làm thế nào để truy cập các tệp được tải lên trong một view Django?
**Mức độ:** `Mid-level`

Các tệp được tải lên có thể truy cập qua request.FILES, là một đối tượng giống dictionary chứa tất cả các tệp đã gửi. Mỗi tệp là một instance UploadedFile với các thuộc tính như name, size và content_type. Để xử lý việc tải lên bằng form, request.FILES phải được truyền vào hàm khởi tạo của form.

### #286. Vai trò của tham số upload_to trong FileField là gì?
**Mức độ:** `Mid-level`

Tham số upload_to xác định thư mục con trong MEDIA_ROOT nơi các tệp sẽ được lưu trữ. Nó có thể là một chuỗi với các mẫu ngày như %Y/%m/%d hoặc một hàm callable trả về đường dẫn một cách động. Điều này cho phép tổ chức tệp theo người dùng, ngày tháng hoặc loại.

### #287. Làm thế nào để cấu hình upload_to nhằm tổ chức tệp theo người dùng và ngày tháng?
**Mức độ:** `Mid-level`

Để tổ chức động, upload_to chấp nhận một hàm callable nhận instance của model và tên tệp. Hàm này có thể xây dựng đường dẫn tùy chỉnh bằng cách dùng các thuộc tính của instance như ID người dùng, kết hợp với ngày hiện tại để có cấu trúc được tổ chức.

### #288. Thư viện Python nào là bắt buộc để sử dụng ImageField?
**Mức độ:** `Mid-level`

Pillow là thư viện xử lý hình ảnh mà ImageField yêu cầu để xác thực rằng các tệp được tải lên là hình ảnh hợp lệ và để trích xuất kích thước của chúng. Django kiểm tra Pillow khi khởi động nếu có ImageField được định nghĩa. Không có Pillow, lỗi ImproperlyConfigured sẽ được nêu ra.

### #289. Làm thế nào để hạn chế các loại tệp được chấp nhận khi tải lên?
**Mức độ:** `Mid-level`

Việc xác thực loại tệp được thực hiện thông qua một trình xác thực tùy chỉnh trong form hoặc model. FileExtensionValidator của Django xác thực phần mở rộng, nhưng content_type hoặc magic number cũng nên được kiểm tra để có bảo mật tối ưu. Thuộc tính accept của HTML là không đủ ở phía máy chủ.

### #290. Tham số nào trong settings.py cấu hình kích thước tối đa của một tệp được tải lên?
**Mức độ:** `Mid-level`

DATA_UPLOAD_MAX_MEMORY_SIZE xác định kích thước tối đa tính bằng byte mà một request có thể có trước khi được ghi vào đĩa. FILE_UPLOAD_MAX_MEMORY_SIZE kiểm soát cụ thể thời điểm một tệp được tải lên chuyển từ bộ đệm bộ nhớ sang tệp tạm. Đối với các tệp lớn, các tham số này cần được điều chỉnh.

### #291. Làm thế nào để phục vụ các tệp media trong môi trường phát triển với Django?
**Mức độ:** `Mid-level`

Trong môi trường phát triển, Django có thể phục vụ các tệp media bằng cách thêm một mẫu URL với static() trong urls.py. Cấu hình này dùng MEDIA_URL và MEDIA_ROOT để ánh xạ URL tới các tệp. Phương pháp này không bao giờ nên được dùng trong môi trường production, nơi một máy chủ web chuyên dụng như nginx nên phục vụ các tệp tĩnh.

### #292. Storage backend mặc định của Django cho các tệp là gì?
**Mức độ:** `Mid-level`

FileSystemStorage là storage backend mặc định của Django. Nó lưu trữ các tệp trên hệ thống tệp cục bộ, sử dụng MEDIA_ROOT làm thư mục cơ sở. Backend này triển khai interface Storage và cung cấp các phương thức để lưu, xóa và truy cập tệp theo cách chuẩn hóa.

### #293. Làm thế nào để cấu hình một storage backend tùy chỉnh cho Amazon S3?
**Mức độ:** `Mid-level`

django-storages là thư viện tiêu chuẩn để tích hợp các storage backend đám mây như S3, Google Cloud Storage hoặc Azure. Sau khi cài đặt, hãy cấu hình DEFAULT_FILE_STORAGE với S3Boto3Storage và thiết lập thông tin xác thực AWS. Mỗi FileField cũng có thể dùng một storage cụ thể thông qua tham số storage.

### #294. Làm thế nào để lấy URL công khai của một tệp được lưu trong FileField?
**Mức độ:** `Mid-level`

Thuộc tính .url của một FileField trả về URL công khai đầy đủ của tệp, được xây dựng từ MEDIA_URL và đường dẫn tương đối đã lưu. URL này được tạo động bởi storage backend, cho phép trừu tượng hóa hoàn toàn hệ thống lưu trữ bên dưới, dù là cục bộ hay đám mây.

### #295. Theo mặc định, điều gì xảy ra khi xóa một instance có FileField?
**Mức độ:** `Mid-level`

Theo mặc định, Django KHÔNG xóa tệp vật lý khi instance bị xóa. Tệp vẫn còn mồ côi trên hệ thống lưu trữ. Để tự động xóa tệp, hãy triển khai một signal pre_delete hoặc post_delete, hoặc dùng django-cleanup vốn tự động hóa hành vi này.

### #296. Làm thế nào để triển khai việc tải lên tệp lớn theo từng chunk?
**Mức độ:** `Mid-level`

Đối với các tệp lớn, UploadedFile của Django cung cấp phương thức chunks() để duyệt qua tệp theo từng phần mà không tải toàn bộ vào bộ nhớ. Kích thước chunk có thể cấu hình. Đối với các tệp rất lớn, các giải pháp như django-chunked-upload hoặc tải trực tiếp lên S3 bằng presigned URL được khuyến nghị.

### #297. Phương pháp tốt nhất để phục vụ các tệp media trong môi trường production là gì?
**Mức độ:** `Mid-level`

Trong môi trường production, các tệp media không bao giờ nên được Django phục vụ trực tiếp vì điều này ảnh hưởng đến hiệu năng. Một máy chủ web như nginx hoặc một CDN nên phục vụ các tệp tĩnh. Đối với triển khai đám mây, các tệp thường được lưu trữ trên S3 hoặc tương đương với một CDN như CloudFront ở phía trước.

### #298. Làm thế nào để bảo mật việc tải tệp lên chống lại các cuộc tấn công độc hại?
**Mức độ:** `Mid-level`

Bảo mật việc tải lên đòi hỏi nhiều lớp: xác thực loại MIME thực qua magic number (không chỉ phần mở rộng), giới hạn kích thước tệp, tạo tên tệp duy nhất để tránh ghi đè, quét tệp bằng phần mềm diệt virus, và không bao giờ thực thi các tệp được tải lên.

### #299. Làm thế nào để bật việc tải tệp lên trong Django REST Framework?
**Mức độ:** `Mid-level`

Trong DRF, các tệp có thể được tải lên qua MultiPartParser hoặc FileUploadParser. Serializer dùng FileField hoặc ImageField. Đối với tải lên qua JSON, cần mã hóa Base64. Request phải dùng multipart/form-data làm content-type để truyền các tệp nhị phân.

### #300. Làm thế nào để tạo presigned URL cho việc tải trực tiếp lên S3 từ trình duyệt?
**Mức độ:** `Mid-level`

Presigned URL cho phép client tải trực tiếp lên S3 mà không cần đi qua máy chủ Django, giảm tải cho máy chủ. Boto3 tạo các URL này bằng generate_presigned_url() hoặc generate_presigned_post(). URL là tạm thời và bao gồm chữ ký AWS. Máy chủ Django chỉ cung cấp URL, không phải tệp.
