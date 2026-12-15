# 17. ActiveStorage

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#343** (`Mid-level`) — Lệnh nào nên được sử dụng để cài đặt ActiveStorage trong một ứng dụng Rails?
- **#344** (`Mid-level`) — Macro nào nên được sử dụng để đính kèm một tệp duy nhất (avatar) vào model User?
- **#345** (`Mid-level`) — Macro nào nên được sử dụng để đính kèm nhiều tệp (documents) vào model Project?
- **#346** (`Mid-level`) — Phương thức nào nên được sử dụng để kiểm tra xem một tệp đã được đính kèm vào một bản ghi hay chưa?
- **#347** (`Mid-level`) — Dịch vụ lưu trữ mặc định (local, S3, v.v.) nên được định nghĩa trong tệp cấu hình nào?
- **#348** (`Mid-level`) — Làm thế nào để đính kèm một tệp được tải lên qua một form vào một model hiện có?
- **#349** (`Mid-level`) — Phương thức nào nên được sử dụng để xóa một tệp đính kèm và blob liên quan của nó?
- **#350** (`Mid-level`) — Làm thế nào để tạo một URL công khai tạm thời để tải xuống một tệp đính kèm?
- **#351** (`Mid-level`) — Vai trò của bảng active_storage_blobs trong kiến trúc ActiveStorage là gì?
- **#352** (`Mid-level`) — Làm thế nào để tạo một biến thể được thay đổi kích thước của một hình ảnh đính kèm với ActiveStorage?
- **#353** (`Mid-level`) — Phương thức nào nên được sử dụng để tạo bản xem trước của một tệp PDF hoặc video?
- **#354** (`Mid-level`) — Làm thế nào để cấu hình ActiveStorage sử dụng Amazon S3 trong môi trường production?
- **#355** (`Mid-level`) — Lợi thế chính của Direct Uploads trong ActiveStorage là gì?
- **#356** (`Mid-level`) — Làm thế nào để xác thực loại tệp (content type) của một tệp đính kèm ActiveStorage?
- **#357** (`Mid-level`) — Sự khác biệt giữa một Blob và một Attachment trong ActiveStorage là gì?
- **#358** (`Mid-level`) — Làm thế nào để cấu hình một dịch vụ mirror để sao chép tệp trên nhiều dịch vụ lưu trữ?
- **#359** (`Mid-level`) — Làm thế nào để tránh vấn đề N+1 khi tải các bản ghi cùng với các tệp đính kèm của chúng?
- **#360** (`Mid-level`) — Bộ xử lý hình ảnh nào được khuyến nghị theo mặc định trong Rails 7+ cho các biến thể?
- **#361** (`Mid-level`) — Làm thế nào để truy cập metadata đã được phân tích của một tệp (kích thước hình ảnh, thời lượng video)?
- **#362** (`Mid-level`) — Làm thế nào để tải nội dung của một tệp đính kèm ở phía máy chủ để xử lý?

---

## Câu hỏi & Câu trả lời nhanh

### #343. Lệnh nào nên được sử dụng để cài đặt ActiveStorage trong một ứng dụng Rails?
**Mức độ:** `Mid-level`

Lệnh rails active_storage:install tạo ra các migration cần thiết để tạo bảng active_storage_blobs và active_storage_attachments. Các bảng này lưu trữ metadata về các tệp được tải lên. Sau khi cài đặt, chạy rails db:migrate để áp dụng các migration vào cơ sở dữ liệu.

### #344. Macro nào nên được sử dụng để đính kèm một tệp duy nhất (avatar) vào model User?
**Mức độ:** `Mid-level`

Macro has_one_attached cho phép đính kèm một tệp duy nhất vào một model. Nó tự động tạo các phương thức avatar, avatar=, avatar.attach, avatar.attached? và avatar.purge. Đối với nhiều tệp, hãy dùng has_many_attached.

### #345. Macro nào nên được sử dụng để đính kèm nhiều tệp (documents) vào model Project?
**Mức độ:** `Mid-level`

Macro has_many_attached cho phép đính kèm nhiều tệp vào một model. Nó tạo các phương thức documents, documents.attach, documents.attached? và documents.purge. Các tệp được lưu trữ trong một collection và có thể được thêm hoặc xóa riêng lẻ.

### #346. Phương thức nào nên được sử dụng để kiểm tra xem một tệp đã được đính kèm vào một bản ghi hay chưa?
**Mức độ:** `Mid-level`

Phương thức attached? trả về true nếu một tệp được đính kèm và false nếu không. Nó tự động có sẵn trên bất kỳ liên kết nào được khai báo với has_one_attached hoặc has_many_attached. Điều này cho phép điều kiện hóa việc hiển thị hoặc xử lý dựa trên sự hiện diện của tệp.

### #347. Dịch vụ lưu trữ mặc định (local, S3, v.v.) nên được định nghĩa trong tệp cấu hình nào?
**Mức độ:** `Mid-level`

Tệp config/storage.yml chứa cấu hình cho tất cả các dịch vụ lưu trữ có sẵn. Mỗi môi trường (development, test, production) có thể dùng một dịch vụ khác nhau bằng cách chỉ định nó trong config.active_storage.service của tệp môi trường tương ứng. Theo mặc định, dịch vụ local lưu trữ tệp trong storage/.

### #348. Làm thế nào để đính kèm một tệp được tải lên qua một form vào một model hiện có?
**Mức độ:** `Mid-level`

Phương thức attach cho phép liên kết một tệp được tải lên với một model. Nó chấp nhận một tham số ActionDispatch::Http::UploadedFile từ một form, hoặc một hash với io, filename và content_type. Đối với has_many_attached, attach thêm tệp mà không xóa các tệp hiện có.

### #349. Phương thức nào nên được sử dụng để xóa một tệp đính kèm và blob liên quan của nó?
**Mức độ:** `Mid-level`

Phương thức purge xóa ngay lập tức tệp đính kèm và blob một cách đồng bộ. Để xóa bất đồng bộ thông qua một background job, hãy dùng purge_later, được khuyến nghị cho các tệp lớn hoặc dịch vụ cloud nhằm tránh chặn yêu cầu HTTP.

### #350. Làm thế nào để tạo một URL công khai tạm thời để tải xuống một tệp đính kèm?
**Mức độ:** `Mid-level`

Helper url_for tạo một URL đã ký tới tệp thông qua controller của ActiveStorage. Đối với các dịch vụ cloud như S3, phương thức service_url tạo một URL được ký trước tạm thời trực tiếp. Các URL được tạo mặc định là an toàn với thời gian hết hạn có thể cấu hình.

### #351. Vai trò của bảng active_storage_blobs trong kiến trúc ActiveStorage là gì?
**Mức độ:** `Mid-level`

Bảng active_storage_blobs lưu trữ metadata của tệp: key (định danh duy nhất), filename, content_type, byte_size, checksum và metadata. Nó không chứa chính tệp đó, vốn được lưu trữ trên dịch vụ đã cấu hình (local, S3, v.v.). Sự tách biệt này cho phép chuyển đổi dịch vụ dễ dàng.

### #352. Làm thế nào để tạo một biến thể được thay đổi kích thước của một hình ảnh đính kèm với ActiveStorage?
**Mức độ:** `Mid-level`

Phương thức variant cho phép biến đổi hình ảnh ngay tức thì bằng cách sử dụng các bộ xử lý hình ảnh đã cấu hình (Vips hoặc MiniMagick). Các biến thể được tạo theo yêu cầu và tự động được lưu vào bộ nhớ đệm. Gem image_processing là bắt buộc để biến đổi.

### #353. Phương thức nào nên được sử dụng để tạo bản xem trước của một tệp PDF hoặc video?
**Mức độ:** `Mid-level`

Phương thức preview tạo một hình ảnh xem trước cho các tệp không phải hình ảnh như PDF và video. Nó sử dụng các previewer có thể cấu hình (Poppler cho PDF, FFmpeg cho video). Khác với variant, preview hoạt động trên các tệp không phải hình ảnh.

### #354. Làm thế nào để cấu hình ActiveStorage sử dụng Amazon S3 trong môi trường production?
**Mức độ:** `Mid-level`

Việc cấu hình S3 được thực hiện trong config/storage.yml bằng cách định nghĩa một dịch vụ loại S3 với credentials AWS. Dịch vụ sau đó được kích hoạt trong config/environments/production.rb thông qua config.active_storage.service = :amazon. Credentials nên được bảo mật qua Rails credentials hoặc biến môi trường.

### #355. Lợi thế chính của Direct Uploads trong ActiveStorage là gì?
**Mức độ:** `Mid-level`

Direct Uploads cho phép tải tệp trực tiếp từ trình duyệt lên dịch vụ lưu trữ (S3, GCS) mà không qua máy chủ Rails. Điều này giảm tải cho máy chủ, cải thiện hiệu suất cho các tệp lớn và tránh timeout. JavaScript được cung cấp tự động xử lý quá trình này.

### #356. Làm thế nào để xác thực loại tệp (content type) của một tệp đính kèm ActiveStorage?
**Mức độ:** `Mid-level`

Rails 6+ bao gồm các xác thực gốc cho ActiveStorage thông qua validates :avatar, content_type: [...]. Đối với các xác thực phức tạp hơn, gem active_storage_validations cung cấp các tùy chọn mở rộng như kích thước tối đa, kích thước hình ảnh và các loại tệp được phép.

### #357. Sự khác biệt giữa một Blob và một Attachment trong ActiveStorage là gì?
**Mức độ:** `Mid-level`

Blob đại diện cho chính tệp đó cùng với metadata của nó (tên, loại, kích thước, key). Attachment là bảng nối đa hình kết nối một Blob với một model cụ thể. Cùng một Blob về mặt kỹ thuật có thể được đính kèm vào nhiều model thông qua các Attachment khác nhau.

### #358. Làm thế nào để cấu hình một dịch vụ mirror để sao chép tệp trên nhiều dịch vụ lưu trữ?
**Mức độ:** `Mid-level`

Một dịch vụ mirror cho phép tự động sao chép tệp trên nhiều dịch vụ lưu trữ để dự phòng hoặc di chuyển. Việc cấu hình được thực hiện trong storage.yml với service: Mirror và danh sách các dịch vụ mirror. Việc đọc thực hiện từ dịch vụ đầu tiên, việc ghi thực hiện trên tất cả.

### #359. Làm thế nào để tránh vấn đề N+1 khi tải các bản ghi cùng với các tệp đính kèm của chúng?
**Mức độ:** `Mid-level`

Scope with_attached_[name] cho phép eager load các tệp đính kèm và blob trong một truy vấn duy nhất. Đối với các liên kết has_many_attached, hãy dùng User.with_attached_documents.all. Nếu không có eager loading này, mỗi lần truy cập một tệp đính kèm sẽ tạo ra các truy vấn bổ sung.

### #360. Bộ xử lý hình ảnh nào được khuyến nghị theo mặc định trong Rails 7+ cho các biến thể?
**Mức độ:** `Mid-level`

Vips (qua libvips) là bộ xử lý mặc định được khuyến nghị kể từ Rails 7 vì nó nhanh hơn đáng kể và sử dụng ít bộ nhớ hơn MiniMagick/ImageMagick. Việc cấu hình được thực hiện qua config.active_storage.variant_processor = :vips. MiniMagick vẫn có sẵn như một lựa chọn thay thế.

### #361. Làm thế nào để truy cập metadata đã được phân tích của một tệp (kích thước hình ảnh, thời lượng video)?
**Mức độ:** `Mid-level`

ActiveStorage tự động phân tích một số tệp thông qua các Analyzer. Metadata được lưu trong trường metadata của blob và có thể truy cập qua blob.metadata. Đối với hình ảnh, bạn nhận được width và height. Đối với video, duration và các thông tin khác. Việc phân tích có thể được kích hoạt thủ công bằng analyze.

### #362. Làm thế nào để tải nội dung của một tệp đính kèm ở phía máy chủ để xử lý?
**Mức độ:** `Mid-level`

Phương thức download lấy nội dung nhị phân của tệp vào bộ nhớ. Đối với các tệp lớn, hãy dùng open với một block để stream tệp mà không tải toàn bộ vào bộ nhớ. Điều này tránh các vấn đề về bộ nhớ khi xử lý các tệp lớn.
