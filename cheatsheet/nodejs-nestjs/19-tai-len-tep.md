# 19. Tải lên tệp

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 0 | Mid-level: 15 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#389** (`Mid-level`) — Nên dùng package nào để xử lý tải lên tệp trong NestJS?
- **#390** (`Mid-level`) — Làm thế nào để tải lên một tệp duy nhất trong một endpoint NestJS?
- **#391** (`Mid-level`) — Làm thế nào để tải lên nhiều tệp từ cùng một field trong NestJS?
- **#392** (`Mid-level`) — Làm thế nào để xác thực kiểu MIME của một tệp được tải lên trong NestJS?
- **#393** (`Mid-level`) — Làm thế nào để giới hạn kích thước tệp được tải lên ở mức 5 MB trong NestJS?
- **#394** (`Mid-level`) — Sự khác biệt giữa diskStorage và memoryStorage trong Multer là gì?
- **#395** (`Mid-level`) — Làm thế nào để tùy chỉnh tên tệp được lưu với diskStorage trong Multer?
- **#396** (`Mid-level`) — Đâu là cách thực hành tốt nhất để xác thực kiểu tệp trong NestJS?
- **#397** (`Mid-level`) — Làm thế nào để xử lý việc tải lên các tệp rất lớn (>1 GB) trong NestJS?
- **#398** (`Mid-level`) — Làm thế nào để tải một tệp trực tiếp lên AWS S3 trong NestJS?
- **#399** (`Mid-level`) — Làm thế nào để xử lý lỗi tải lên tệp trong NestJS?
- **#400** (`Mid-level`) — Làm thế nào để ngăn chặn các cuộc tấn công path traversal khi tải lên tệp?
- **#401** (`Mid-level`) — Khi nào nên xóa các tệp tạm được tải lên bằng diskStorage?
- **#402** (`Mid-level`) — Làm thế nào để tải lên tệp từ nhiều field khác nhau trong cùng một endpoint?
- **#403** (`Mid-level`) — Lợi thế của ParseFilePipe được giới thiệu trong NestJS 9+ là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #389. Nên dùng package nào để xử lý tải lên tệp trong NestJS?
**Mức độ:** `Mid-level`

NestJS sử dụng Multer thông qua @nestjs/platform-express để xử lý các lần tải lên multipart/form-data. Multer được tích hợp mặc định với nền tảng Express của NestJS. Nó cung cấp các decorator như @UseInterceptors(FileInterceptor()) để đơn giản hóa việc tải lên. Express-fileupload và body-parser không được khuyến nghị với NestJS.

### #390. Làm thế nào để tải lên một tệp duy nhất trong một endpoint NestJS?
**Mức độ:** `Mid-level`

FileInterceptor('file') là decorator để tải lên một tệp duy nhất, trong đó 'file' là tên field của biểu mẫu. FilesInterceptor dùng cho nhiều tệp từ cùng một field, FileFieldsInterceptor cho nhiều field khác nhau. Chỉ riêng @UploadedFile() sẽ không hoạt động nếu thiếu interceptor.

### #391. Làm thế nào để tải lên nhiều tệp từ cùng một field trong NestJS?
**Mức độ:** `Mid-level`

FilesInterceptor('files', 10) cho phép tải lên tối đa 10 tệp từ field 'files'. Tham số thứ hai giới hạn số lượng tệp. FileInterceptor dùng cho một tệp duy nhất, AnyFilesInterceptor cho tất cả các field không giới hạn, và việc dùng nhiều FileInterceptor không hoạt động.

### #392. Làm thế nào để xác thực kiểu MIME của một tệp được tải lên trong NestJS?
**Mức độ:** `Mid-level`

fileFilter là phương thức được khuyến nghị của Multer để xác thực kiểu tệp trước khi tải lên. Nó cho phép từ chối tệp ngay lập tức bằng một callback. Việc kiểm tra sau khi tải lên gây lãng phí băng thông, class-validator không xử lý tệp, và một middleware tùy chỉnh thì khó bảo trì hơn.

### #393. Làm thế nào để giới hạn kích thước tệp được tải lên ở mức 5 MB trong NestJS?
**Mức độ:** `Mid-level`

Tùy chọn limits.fileSize của Multer tự động từ chối các tệp quá lớn trước khi xử lý hoàn toàn (tính bằng byte). Việc kiểm tra sau khi tải lên gây lãng phí tài nguyên, maxBodySize ảnh hưởng đến tất cả các request (không chỉ riêng tệp), và @MaxFileSize không tồn tại sẵn.

### #394. Sự khác biệt giữa diskStorage và memoryStorage trong Multer là gì?
**Mức độ:** `Mid-level`

diskStorage ghi tệp vào ổ cứng (có sẵn file.path), memoryStorage lưu chúng trong RAM dưới dạng Buffer (file.buffer). memoryStorage hữu ích cho việc xử lý ngay lập tức hoặc tải lên S3, nhưng bị giới hạn bởi RAM. diskStorage phù hợp với các tệp lớn cần lưu trữ lâu dài.

### #395. Làm thế nào để tùy chỉnh tên tệp được lưu với diskStorage trong Multer?
**Mức độ:** `Mid-level`

Hàm filename của diskStorage cho phép tạo tên tùy chỉnh trước khi lưu (ví dụ: UUID + phần mở rộng). Việc đổi tên sau khi tải lên tạo ra các tệp tạm không cần thiết, originalname chỉ là một field để đọc, và fileNaming không tồn tại trong @UseInterceptors.

### #396. Đâu là cách thực hành tốt nhất để xác thực kiểu tệp trong NestJS?
**Mức độ:** `Mid-level`

Xác thực vững chắc kết hợp fileFilter cho kiểu MIME (ví dụ: image/jpeg) và kiểm tra phần mở rộng (ví dụ: .jpg) vì MIME có thể bị giả mạo. Chỉ kiểm tra một trong hai là không đủ về mặt bảo mật. Đừng bao giờ tin tưởng client mà không có xác thực phía máy chủ.

### #397. Làm thế nào để xử lý việc tải lên các tệp rất lớn (>1 GB) trong NestJS?
**Mức độ:** `Mid-level`

Đối với các tệp lớn, diskStorage ghi theo từng chunk (streaming) mà không nạp tất cả vào bộ nhớ, tránh được crash. memoryStorage gây quá tải RAM, việc tăng fileSize không giải quyết được vấn đề bộ nhớ, và nạp tất cả cùng lúc sẽ làm nghẽn máy chủ.

### #398. Làm thế nào để tải một tệp trực tiếp lên AWS S3 trong NestJS?
**Mức độ:** `Mid-level`

memoryStorage lưu trong RAM (file.buffer), sau đó AWS SDK v3 (PutObjectCommand) gửi lên S3 mà không ghi xuống đĩa. diskStorage + sao chép tạo ra các tệp tạm không cần thiết, multer-s3 đã lỗi thời (AWS SDK v2), và việc tải lên trực tiếp từ client yêu cầu signed URLs (mẫu khác).

### #399. Làm thế nào để xử lý lỗi tải lên tệp trong NestJS?
**Mức độ:** `Mid-level`

fileFilter từ chối các tệp không hợp lệ trước khi tải lên, try/catch trong controller xử lý các lỗi của Multer (ví dụ: LIMIT_FILE_SIZE). Multer ném ra lỗi nhưng chúng phải được xử lý, file === undefined không phải là lỗi (thiếu tệp), và @Catch(MulterError) là khả thi nhưng ít phổ biến hơn.

### #400. Làm thế nào để ngăn chặn các cuộc tấn công path traversal khi tải lên tệp?
**Mức độ:** `Mid-level`

Việc tạo một tên an toàn (ví dụ: UUID + phần mở rộng) ngăn chặn các đường dẫn độc hại (../, ../../etc/passwd). Đừng bao giờ dùng originalname trực tiếp, fileFilter chỉ bảo vệ nội dung (không phải đường dẫn), và thư mục gốc làm lộ mã nguồn.

### #401. Khi nào nên xóa các tệp tạm được tải lên bằng diskStorage?
**Mức độ:** `Mid-level`

Việc xóa thủ công các tệp tạm (fs.unlink) trong khối finally giúp tránh làm đầy đĩa. Hệ thống không tự động xóa, Multer không có chức năng tự động xóa (ngoại trừ memoryStorage nơi chúng nằm trong RAM), và giữ tất cả các tệp sẽ làm đầy đĩa.

### #402. Làm thế nào để tải lên tệp từ nhiều field khác nhau trong cùng một endpoint?
**Mức độ:** `Mid-level`

FileFieldsInterceptor([{ name: 'avatar', maxCount: 1 }, { name: 'photos', maxCount: 5 }]) xử lý nhiều field với các giới hạn khác nhau. Việc dùng nhiều FileInterceptor không hoạt động, FilesInterceptor dùng cho một field duy nhất, và tạo nhiều endpoint thì kém hiệu quả.

### #403. Lợi thế của ParseFilePipe được giới thiệu trong NestJS 9+ là gì?
**Mức độ:** `Mid-level`

ParseFilePipe cho phép xác thực tệp theo kiểu khai báo (kích thước, kiểu) thông qua các validator như MaxFileSizeValidator, FileTypeValidator. Nó không làm cho việc tải lên nhanh hơn, không hỗ trợ S3 một cách tự nhiên, và bổ sung cho Multer (không thay thế nó).
