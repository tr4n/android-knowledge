# 11. Phát triển Web API

- **Công nghệ:** .NET (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục .NET](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#206** (`Mid-level`) — Nguyên tắc REST nào yêu cầu API không lưu trữ trạng thái session giữa các request?
- **#207** (`Mid-level`) — HTTP verb nào nên được dùng để tạo một resource mới trong REST API?
- **#208** (`Mid-level`) — Status code HTTP nào nên được trả về sau khi tạo resource thành công bằng POST?
- **#209** (`Mid-level`) — Sự khác biệt chính giữa PUT và PATCH trong REST API là gì?
- **#210** (`Mid-level`) — Status code HTTP nào nên được trả về khi resource được yêu cầu không tồn tại?
- **#211** (`Mid-level`) — HTTP verb nào idempotent và cho phép thay thế hoặc tạo resource tại một URI cụ thể?
- **#212** (`Mid-level`) — Status code HTTP nào nên được trả về sau khi xóa resource thành công bằng DELETE?
- **#213** (`Mid-level`) — Chiến lược versioning REST API nào phổ biến nhất và dễ thấy nhất đối với client?
- **#214** (`Mid-level`) — Client REST chỉ ra cho server định dạng dữ liệu mong muốn trong phản hồi như thế nào?
- **#215** (`Mid-level`) — Idempotence trong ngữ cảnh REST API là gì?
- **#216** (`Mid-level`) — Mẫu phân trang nào hiệu suất nhất cho các dataset lớn và động?
- **#217** (`Mid-level`) — Status code HTTP nào nên được trả về khi xác thực dữ liệu phía server thất bại?
- **#218** (`Mid-level`) — Nên triển khai việc lọc một cách nhất quán trong REST API như thế nào?
- **#219** (`Mid-level`) — Status code HTTP nào nên được trả về khi người dùng thiếu quyền cần thiết để truy cập một resource?
- **#220** (`Mid-level`) — Đâu là phương pháp tốt nhất để trả về các lỗi xác thực chi tiết trong REST API?
- **#221** (`Mid-level`) — Lợi ích chính của HATEOAS (Hypermedia As The Engine Of Application State) trong REST API là gì?
- **#222** (`Mid-level`) — Nên triển khai rate limiting trong REST API như thế nào?
- **#223** (`Mid-level`) — Quy ước đặt tên được khuyến nghị cho các endpoint REST API là gì?
- **#224** (`Mid-level`) — Status code HTTP nào nên được trả về cho một request bất đồng bộ đã được chấp nhận nhưng chưa được xử lý?
- **#225** (`Mid-level`) — Nên xử lý việc sắp xếp trong REST API theo cách chuẩn như thế nào?
- **#226** (`Mid-level`) — Đâu là phương pháp tốt nhất để tài liệu hóa một REST API công khai?
- **#227** (`Mid-level`) — Mục tiêu chính của nguyên tắc Uniform Interface trong REST là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #206. Nguyên tắc REST nào yêu cầu API không lưu trữ trạng thái session giữa các request?
**Mức độ:** `Mid-level`

Nguyên tắc statelessness yêu cầu mỗi request chứa tất cả thông tin cần thiết để được xử lý. Server không lưu trữ bất kỳ ngữ cảnh session nào giữa các lệnh gọi. Điều này cải thiện khả năng mở rộng vì request có thể được xử lý bởi bất kỳ server nào mà không cần chia sẻ trạng thái.

### #207. HTTP verb nào nên được dùng để tạo một resource mới trong REST API?
**Mức độ:** `Mid-level`

POST là HTTP verb tiêu chuẩn để tạo resource mới. Nó không idempotent: mỗi lệnh gọi tạo một instance mới. Server thường xác định URI của resource đã tạo và trả về qua header Location với status 201 Created.

### #208. Status code HTTP nào nên được trả về sau khi tạo resource thành công bằng POST?
**Mức độ:** `Mid-level`

Status code 201 Created cho biết một resource mới đã được tạo thành công. Nó nên đi kèm với header Location chứa URI của resource đã tạo. Điều này cho phép client lấy ngay resource qua GET, không giống 200 OK vốn không cung cấp ngữ nghĩa này.

### #209. Sự khác biệt chính giữa PUT và PATCH trong REST API là gì?
**Mức độ:** `Mid-level`

PUT thực hiện thay thế hoàn toàn resource và yêu cầu gửi tất cả các thuộc tính. PATCH thực hiện cập nhật một phần bằng cách chỉ gửi các trường được sửa đổi. PUT idempotent trong khi PATCH có thể có hoặc không tùy thuộc vào cách triển khai. Dùng PATCH để tiết kiệm băng thông khi thực hiện sửa đổi một phần.

### #210. Status code HTTP nào nên được trả về khi resource được yêu cầu không tồn tại?
**Mức độ:** `Mid-level`

Status code 404 Not Found cho biết resource được yêu cầu không được tìm thấy trên server. Điều quan trọng là phải phân biệt với 400 Bad Request (request sai định dạng) và 401 Unauthorized (yêu cầu xác thực). 404 phù hợp ngay cả khi resource trước đó tồn tại nhưng đã bị xóa.

### #211. HTTP verb nào idempotent và cho phép thay thế hoặc tạo resource tại một URI cụ thể?
**Mức độ:** `Mid-level`

PUT idempotent: gọi PUT nhiều lần với cùng dữ liệu tạo ra cùng kết quả. Nó cho phép tạo resource nếu chưa tồn tại hoặc thay thế hoàn toàn nếu đã tồn tại. Không giống POST, client chỉ định URI của resource thay vì để server tạo ra.

### #212. Status code HTTP nào nên được trả về sau khi xóa resource thành công bằng DELETE?
**Mức độ:** `Mid-level`

Status code 204 No Content phổ biến nhất để chỉ ra việc xóa thành công mà không có nội dung phản hồi. Thay vào đó, 200 OK có thể được dùng nếu phản hồi chứa thông tin về thao tác. 204 được ưa chuộng vì tiết kiệm băng thông bằng cách tránh gửi response body không cần thiết.

### #213. Chiến lược versioning REST API nào phổ biến nhất và dễ thấy nhất đối với client?
**Mức độ:** `Mid-level`

Versioning trong URL là chiến lược phổ biến và rõ ràng nhất. Nó làm cho phiên bản hiển thị ngay trong URI và giúp dễ debug. Mặc dù versioning qua HTTP header tuân thủ hơn các nguyên tắc REST thuần túy, versioning URL cung cấp khả năng khám phá và dễ sử dụng tốt hơn.

### #214. Client REST chỉ ra cho server định dạng dữ liệu mong muốn trong phản hồi như thế nào?
**Mức độ:** `Mid-level`

Header Accept cho phép client chỉ định các kiểu MIME được chấp nhận cho phản hồi. Server dùng content negotiation để trả về định dạng phù hợp trong số những định dạng được hỗ trợ. Ví dụ, Accept: application/json yêu cầu JSON, còn Accept: application/xml yêu cầu XML. Server có thể trả về 406 Not Acceptable nếu không hỗ trợ bất kỳ định dạng nào được yêu cầu.

### #215. Idempotence trong ngữ cảnh REST API là gì?
**Mức độ:** `Mid-level`

Một thao tác idempotent tạo ra cùng kết quả phía server dù được thực thi một hay nhiều lần với cùng các tham số. GET, PUT và DELETE là idempotent, không giống POST tạo ra resource mới ở mỗi lần gọi. Idempotence rất quan trọng cho độ tin cậy của hệ thống phân tán, cho phép tự động thử lại khi lỗi mạng.

### #216. Mẫu phân trang nào hiệu suất nhất cho các dataset lớn và động?
**Mức độ:** `Mid-level`

Phân trang dựa trên cursor sử dụng một con trỏ mờ trỏ tới một mục cụ thể thay vì offset số. Nó tránh được vấn đề dữ liệu trùng lặp hoặc bị thiếu khi chèn/xóa trong lúc điều hướng. Không giống offset cần duyệt qua N hàng, cursor cho phép truy cập trực tiếp qua index, mang lại hiệu suất ổn định ngay cả với hàng triệu bản ghi.

### #217. Status code HTTP nào nên được trả về khi xác thực dữ liệu phía server thất bại?
**Mức độ:** `Mid-level`

Status code 400 Bad Request cho biết request bị sai định dạng hoặc chứa dữ liệu không hợp lệ. Nó nên đi kèm với một response body mô tả chi tiết các lỗi xác thực cho từng trường. 422 Unprocessable Entity đôi khi được dùng để phân biệt lỗi xác thực với lỗi cú pháp, nhưng 400 vẫn là chuẩn phổ biến nhất.

### #218. Nên triển khai việc lọc một cách nhất quán trong REST API như thế nào?
**Mức độ:** `Mid-level`

Query parameter là chuẩn cho việc lọc vì chúng duy trì ngữ nghĩa GET và cho phép đánh dấu các truy vấn đã lọc. Mỗi trường có thể lọc trở thành một tham số tùy chọn. Cách tiếp cận này trực quan, dễ cache và tương thích với HTTP caching. Tránh đặt bộ lọc trong request body với GET vì điều đó vi phạm các nguyên tắc REST.

### #219. Status code HTTP nào nên được trả về khi người dùng thiếu quyền cần thiết để truy cập một resource?
**Mức độ:** `Mid-level`

Status code 403 Forbidden cho biết người dùng đã được xác thực nhưng thiếu quyền cần thiết. Nó khác với 401 Unauthorized vốn báo hiệu thiếu xác thực. 403 là dứt khoát: thử lại với cùng thông tin đăng nhập sẽ luôn thất bại, không giống 401 nơi việc cung cấp thông tin đăng nhập hợp lệ sẽ giải quyết vấn đề.

### #220. Đâu là phương pháp tốt nhất để trả về các lỗi xác thực chi tiết trong REST API?
**Mức độ:** `Mid-level`

Trả về một đối tượng JSON có cấu trúc với lỗi theo từng trường cho phép client hiển thị thông báo nhắm trúng tới người dùng. Định dạng ProblemDetails (RFC 7807) chuẩn hóa cấu trúc này với type, title, status, detail và errors. Điều này cải thiện trải nghiệm nhà phát triển và tạo thuận lợi cho việc tích hợp phía client bằng cách tránh phân tích các thông báo lỗi thô.

### #221. Lợi ích chính của HATEOAS (Hypermedia As The Engine Of Application State) trong REST API là gì?
**Mức độ:** `Mid-level`

HATEOAS cho phép client khám phá động các hành động khả dụng thông qua các liên kết hypermedia có trong phản hồi. Điều này giảm sự ràng buộc giữa client và server vì client không cần biết trước tất cả các URL. Server có thể thay đổi cấu trúc URL mà không làm hỏng client, cải thiện khả năng tiến hóa của API.

### #222. Nên triển khai rate limiting trong REST API như thế nào?
**Mức độ:** `Mid-level`

Các HTTP header chuẩn hóa (X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset) thông báo cho client về hạn mức và thời điểm thử lại. Trả về 429 Too Many Requests với header Retry-After cho biết rõ ràng đã vượt hạn mức. Cách tiếp cận này cho phép client triển khai backoff thông minh và cải thiện khả năng phục hồi của hệ sinh thái.

### #223. Quy ước đặt tên được khuyến nghị cho các endpoint REST API là gì?
**Mức độ:** `Mid-level`

Tên số nhiều cho collection là chuẩn REST vì chúng phản ánh bản chất đa resource của collection. Kebab-case (chữ thường với dấu gạch ngang) cải thiện khả năng đọc và tính nhất quán. Ví dụ, /api/users/123/billing-addresses/456 rõ ràng hơn /api/User/123/BillingAddress/456. Tránh động từ trong URL vì HTTP verb đã chỉ ra hành động.

### #224. Status code HTTP nào nên được trả về cho một request bất đồng bộ đã được chấp nhận nhưng chưa được xử lý?
**Mức độ:** `Mid-level`

Status code 202 Accepted cho biết request đã được chấp nhận để xử lý nhưng chưa hoàn tất. Nó được dùng cho các thao tác bất đồng bộ chạy lâu. Phản hồi có thể bao gồm header Location trỏ tới một resource trạng thái cho phép theo dõi tiến trình. Điều này tránh việc chặn client trong nhiều phút trên một request HTTP đồng bộ.

### #225. Nên xử lý việc sắp xếp trong REST API theo cách chuẩn như thế nào?
**Mức độ:** `Mid-level`

Một query parameter chuyên dụng (như sortBy hoặc orderBy) với cú pháp field:direction mang lại tính linh hoạt và rõ ràng. Ví dụ, sortBy=createdAt:desc hoặc sortBy=name:asc,price:desc cho sắp xếp nhiều trường. Cách tiếp cận này trực quan, dễ phân tích phía server và tương thích với HTTP caching. Tránh trộn lẫn việc sắp xếp và lọc trong một tham số phức tạp duy nhất.

### #226. Đâu là phương pháp tốt nhất để tài liệu hóa một REST API công khai?
**Mức độ:** `Mid-level`

OpenAPI (trước đây là Swagger) là tiêu chuẩn thực tế để tài liệu hóa REST API. Nó tự động tạo tài liệu tương tác từ mã, đảm bảo tính nhất quán giữa tài liệu và triển khai, và cho phép tạo client trong nhiều ngôn ngữ khác nhau. ASP.NET Core tích hợp sẵn Swashbuckle để tạo đặc tả OpenAPI và Swagger UI.

### #227. Mục tiêu chính của nguyên tắc Uniform Interface trong REST là gì?
**Mức độ:** `Mid-level`

Giao diện đồng nhất áp đặt các ràng buộc kiến trúc chuẩn hóa (định danh resource, thao tác qua biểu diễn, thông điệp tự mô tả, HATEOAS) tách rời việc triển khai khỏi giao diện. Điều này cho phép các thành phần tiến hóa độc lập, đơn giản hóa kiến trúc tổng thể và cải thiện khả năng quan sát các tương tác. Đây là ràng buộc đặc trưng của REST so với các kiến trúc phân tán khác.
