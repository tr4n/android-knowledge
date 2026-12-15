# 17. Thiết kế API REST

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#336** (`Mid-level`) — Nguyên tắc cơ bản của REST là gì?
- **#337** (`Mid-level`) — Nên dùng phương thức HTTP nào cho thao tác cập nhật toàn bộ tài nguyên có tính idempotent?
- **#338** (`Mid-level`) — Nên trả về mã HTTP nào sau khi tạo thành công một tài nguyên mới?
- **#339** (`Mid-level`) — Sự khác biệt chính nào phân biệt API REST với API RPC?
- **#340** (`Mid-level`) — Nguyên tắc statelessness trong REST có nghĩa là gì?
- **#341** (`Mid-level`) — Nên tuân theo quy ước nào để đặt tên URI tài nguyên REST?
- **#342** (`Mid-level`) — Chiến lược versioning REST nào phổ biến nhất và đơn giản nhất để triển khai?
- **#343** (`Mid-level`) — Phương pháp phân trang nào được khuyến nghị cho các dataset lớn với việc chèn dữ liệu thường xuyên?
- **#344** (`Mid-level`) — Làm thế nào để triển khai lọc tài nguyên trong một API REST?
- **#345** (`Mid-level`) — Nên dùng quy ước nào để sắp xếp các collection REST?
- **#346** (`Mid-level`) — Làm thế nào để mô hình hóa quan hệ cha-con trong các URI REST?
- **#347** (`Mid-level`) — Cấu trúc phản hồi JSON nào thúc đẩy tính nhất quán trong một API REST?
- **#348** (`Mid-level`) — Định dạng phản hồi lỗi REST nào cung cấp nhiều thông tin nhất cho client?
- **#349** (`Mid-level`) — Làm thế nào để cho phép client chỉ định định dạng phản hồi mong muốn?
- **#350** (`Mid-level`) — Nguyên tắc HATEOAS trong REST là gì?
- **#351** (`Mid-level`) — Những header HTTP chuẩn nào truyền đạt giới hạn tốc độ của API?
- **#352** (`Mid-level`) — Lợi thế chính của việc dùng OpenAPI (Swagger) để lập tài liệu cho một API REST là gì?
- **#353** (`Mid-level`) — Làm thế nào để cho phép client chỉ lấy một số trường nhất định của tài nguyên?
- **#354** (`Mid-level`) — Nên dùng những header HTTP nào để kiểm soát việc caching phản hồi REST?
- **#355** (`Mid-level`) — Đâu là phương pháp tốt nhất để loại bỏ (deprecate) một endpoint REST?

---

## Câu hỏi & Câu trả lời nhanh

### #336. Nguyên tắc cơ bản của REST là gì?
**Mức độ:** `Mid-level`

REST dựa trên nguyên tắc biểu diễn các tài nguyên có thể truy cập thông qua các URI duy nhất. Mỗi tài nguyên (user, product, order) có một URI và có thể được thao tác thông qua các động từ HTTP chuẩn (GET, POST, PUT, DELETE). Mô hình hướng tài nguyên này cho phép một kiến trúc có khả năng mở rộng và tách rời, nơi máy chủ không lưu trữ trạng thái phiên của client.

### #337. Nên dùng phương thức HTTP nào cho thao tác cập nhật toàn bộ tài nguyên có tính idempotent?
**Mức độ:** `Mid-level`

PUT có tính idempotent và thay thế hoàn toàn tài nguyên. Gọi PUT nhiều lần với cùng dữ liệu tạo ra kết quả giống như một lần gọi duy nhất. Ngược lại, POST không idempotent (sẽ tạo nhiều tài nguyên), PATCH thực hiện cập nhật một phần, và DELETE xóa tài nguyên. Tính idempotent của PUT đảm bảo an toàn khi retry trong trường hợp lỗi mạng.

### #338. Nên trả về mã HTTP nào sau khi tạo thành công một tài nguyên mới?
**Mức độ:** `Mid-level`

Mã 201 Created cho biết một tài nguyên đã được tạo thành công. Nó đi kèm một header Location trỏ tới URI của tài nguyên mới. Mã 200 OK quá chung chung cho việc tạo, 204 No Content được dùng khi không có body phản hồi, và 202 Accepted báo hiệu việc xử lý bất đồng bộ chưa hoàn tất.

### #339. Sự khác biệt chính nào phân biệt API REST với API RPC?
**Mức độ:** `Mid-level`

REST cung cấp các tài nguyên được thao tác qua các động từ HTTP chuẩn, trong khi RPC cung cấp các hành động (thủ tục) được gọi với tham số. Ví dụ, REST dùng DELETE /users/123 trong khi RPC sẽ dùng POST /deleteUser với {id: 123}. REST ưu tiên tách rời và HTTP caching, trong khi RPC ưu tiên hướng hành động cho các thao tác phức tạp.

### #340. Nguyên tắc statelessness trong REST có nghĩa là gì?
**Mức độ:** `Mid-level`

Mỗi request phải chứa tất cả thông tin cần thiết để được xử lý, mà không phụ thuộc vào trạng thái lưu ở phía máy chủ giữa các request. Máy chủ không duy trì phiên của client. Điều này cho phép mở rộng theo chiều ngang dễ dàng vì request có thể được xử lý bởi bất kỳ máy chủ nào. Thông tin xác thực (JWT, API key) được gửi kèm mỗi request.

### #341. Nên tuân theo quy ước nào để đặt tên URI tài nguyên REST?
**Mức độ:** `Mid-level`

URI REST nên dùng danh từ số nhiều cho các collection (GET /users, POST /users, GET /users/123). Quy ước này nhất quán và dễ đoán đối với lập trình viên. Nên tránh động từ trong URI vì các hành động được biểu đạt qua các phương thức HTTP. CamelCase và dấu gạch dưới kém dễ đọc hơn dấu gạch ngang đối với URI nhiều từ.

### #342. Chiến lược versioning REST nào phổ biến nhất và đơn giản nhất để triển khai?
**Mức độ:** `Mid-level`

Versioning bằng URI (GET /v1/users, GET /v2/users) phổ biến nhất vì đơn giản, rõ ràng và dễ kiểm thử với các công cụ như curl. Versioning bằng header (Accept: application/vnd.api.v2+json) tuân thủ REST tốt hơn nhưng kém rõ ràng hơn. Query parameter (?version=2) làm rối URI. Versioning bằng subdomain (api-v2.example.com) làm phức tạp hạ tầng.

### #343. Phương pháp phân trang nào được khuyến nghị cho các dataset lớn với việc chèn dữ liệu thường xuyên?
**Mức độ:** `Mid-level`

Phân trang dựa trên cursor sử dụng một con trỏ mờ tới một phần tử cụ thể (GET /users?cursor=abc123) và tránh các vấn đề offset khi chèn dữ liệu trong lúc phân trang. Phân trang offset/limit (trang 2 = bỏ qua 20) có thể bỏ sót hoặc lặp phần tử nếu collection thay đổi. Phân trang theo trang tương đương với offset/limit. Tải toàn bộ không có khả năng mở rộng.

### #344. Làm thế nào để triển khai lọc tài nguyên trong một API REST?
**Mức độ:** `Mid-level`

Query parameter cho phép lọc linh hoạt và dễ đọc (GET /users?status=active&role=admin). Chúng là tùy chọn và không ảnh hưởng đến cấu trúc URI. Tạo endpoint riêng cho mỗi bộ lọc (GET /users/active) không có khả năng mở rộng. Dùng POST với body để lọc vi phạm nguyên tắc REST về việc dùng GET để đọc. Header được dành cho metadata, không phải để lọc nghiệp vụ.

### #345. Nên dùng quy ước nào để sắp xếp các collection REST?
**Mức độ:** `Mid-level`

Quy ước sort với tiền tố dấu trừ cho thứ tự giảm dần (GET /users?sort=-created_at,name) rõ ràng và súc tích. Dấu trừ chỉ DESC, không có chỉ ASC. Tách thành hai tham số (sortBy và order) thì dài dòng hơn. Header không phù hợp cho các tham số truy vấn nghiệp vụ. Dùng POST để sắp xếp vi phạm nguyên tắc REST về việc dùng GET để đọc không có tác dụng phụ.

### #346. Làm thế nào để mô hình hóa quan hệ cha-con trong các URI REST?
**Mức độ:** `Mid-level`

Các tài nguyên lồng nhau phản ánh hệ thống phân cấp (GET /users/123/orders, POST /users/123/orders). Điều này làm rõ ngữ cảnh và phạm vi của tài nguyên con. Giới hạn tối đa 2 cấp tránh được các URI phức tạp. Đối với các thao tác trên một đơn hàng cụ thể không có ngữ cảnh người dùng, dùng GET /orders/456 đơn giản hơn. Lồng quá mức (3+ cấp) khiến API khó sử dụng.

### #347. Cấu trúc phản hồi JSON nào thúc đẩy tính nhất quán trong một API REST?
**Mức độ:** `Mid-level`

Bọc dữ liệu trong một object với các khóa chuẩn (data, meta, errors) cho phép thêm metadata về phân trang, cache hoặc lỗi một cách nhất quán. Ví dụ {data: [...], meta: {total: 100, page: 1}}. Trả về mảng trực tiếp [...] ngăn việc thêm metadata. Một mảng các thông báo làm phức tạp việc parse. Phản hồi văn bản không có cấu trúc.

### #348. Định dạng phản hồi lỗi REST nào cung cấp nhiều thông tin nhất cho client?
**Mức độ:** `Mid-level`

Một phản hồi có cấu trúc với mã HTTP phù hợp, thông báo lỗi, mã lỗi duy nhất và chi tiết cho phép client xử lý lỗi một cách chính xác. Ví dụ 400 Bad Request với {error: 'VALIDATION_ERROR', message: 'Invalid email', details: [{field: 'email', issue: 'format'}]}. Một thông báo văn bản đơn giản thiếu cấu trúc. Chỉ mã HTTP thì thiếu ngữ cảnh. Một mảng lỗi không có cấu trúc làm phức tạp việc parse.

### #349. Làm thế nào để cho phép client chỉ định định dạng phản hồi mong muốn?
**Mức độ:** `Mid-level`

Header Accept cho phép thương lượng nội dung chuẩn (Accept: application/json hoặc Accept: application/xml). Máy chủ chọn định dạng được hỗ trợ và trả về Content-Type tương ứng. Đây là cơ chế HTTP chuẩn. Query parameter (?format=json) ít RESTful hơn nhưng đơn giản hơn. Phần mở rộng URI (/users.json) làm rối URI. Dùng POST để chỉ định định dạng vi phạm nguyên tắc GET không có tác dụng phụ.

### #350. Nguyên tắc HATEOAS trong REST là gì?
**Mức độ:** `Mid-level`

HATEOAS (Hypermedia As The Engine Of Application State) nghĩa là các phản hồi bao gồm các liên kết tới các hành động khả thi tiếp theo. Ví dụ, một phản hồi GET /orders/123 có thể chứa {id: 123, status: 'pending', links: [{rel: 'cancel', href: '/orders/123/cancel'}]}. Điều này khiến API tự mô tả và tách rời, vì client đi theo các liên kết được cung cấp thay vì tự xây dựng URI. Ít API triển khai nó đầy đủ trên thực tế.

### #351. Những header HTTP chuẩn nào truyền đạt giới hạn tốc độ của API?
**Mức độ:** `Mid-level`

Các header X-RateLimit-Limit (hạn ngạch tổng), X-RateLimit-Remaining (số request còn lại) và X-RateLimit-Reset (timestamp reset) là một chuẩn de facto. Chúng cho phép client điều chỉnh hành vi để tránh mã 429 Too Many Requests. Header tùy chỉnh X-Quota không tuân theo quy ước. Một thông báo trong body không thể parse tự động. Chỉ mã 429 thì không cung cấp thông tin phòng ngừa.

### #352. Lợi thế chính của việc dùng OpenAPI (Swagger) để lập tài liệu cho một API REST là gì?
**Mức độ:** `Mid-level`

OpenAPI cho phép tự động tạo tài liệu tương tác, client SDK bằng nhiều ngôn ngữ, và bộ kiểm tra hợp lệ request/response. Spec YAML/JSON có thể đọc được bởi máy và con người. Swagger UI cung cấp một playground để kiểm thử API. Điều này giảm thời gian phát triển và đảm bảo tính nhất quán giữa code và tài liệu. Chỉ markdown thì không thể đọc được bởi máy. Comment code không tạo ra giao diện. Postman collection không được chuẩn hóa.

### #353. Làm thế nào để cho phép client chỉ lấy một số trường nhất định của tài nguyên?
**Mức độ:** `Mid-level`

Query parameter fields cho phép chỉ định các trường mong muốn (GET /users/123?fields=id,name,email). Điều này giảm băng thông và cải thiện hiệu năng cho client di động hoặc tài nguyên lớn. GraphQL cung cấp nhiều linh hoạt hơn nhưng là một mô hình khác. Nhiều endpoint (GET /users/123/minimal) làm tăng số route. Dùng POST để lọc vi phạm nguyên tắc REST về GET không có tác dụng phụ.

### #354. Nên dùng những header HTTP nào để kiểm soát việc caching phản hồi REST?
**Mức độ:** `Mid-level`

Các header Cache-Control (ví dụ: max-age=3600, private), ETag (định danh phiên bản) và Last-Modified cho phép caching HTTP hiệu quả. Client có thể gửi If-None-Match hoặc If-Modified-Since để xác thực có điều kiện, và nhận 304 Not Modified nếu không thay đổi. Điều này giảm băng thông. Header tùy chỉnh X-Cache không phải chuẩn. Query parameter kém thanh lịch hơn. Body JSON không được các proxy HTTP diễn giải.

### #355. Đâu là phương pháp tốt nhất để loại bỏ (deprecate) một endpoint REST?
**Mức độ:** `Mid-level`

Thêm một header Sunset (RFC 8594) với ngày gỡ bỏ, một header Warning với thông báo mô tả, và lập tài liệu việc di chuyển trong changelog của API cho phép client chuẩn bị. Duy trì endpoint cũ trong giai đoạn chuyển tiếp (6-12 tháng) tránh việc đứt gãy đột ngột. Trả về 410 Gone ngay lập tức làm hỏng client. Chuyển hướng 301 tới phiên bản mới có thể gây lỗi nếu API đã thay đổi. Không thông báo là thiếu tôn trọng.
