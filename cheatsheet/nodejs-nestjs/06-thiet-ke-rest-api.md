# 06. Thiết kế REST API

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#114** (`Junior`) — Phương thức HTTP nào phù hợp để lấy danh sách tài nguyên?
- **#115** (`Junior`) — Phương thức HTTP nào là idempotent và thay thế hoàn toàn một tài nguyên đã tồn tại?
- **#116** (`Junior`) — Sự khác biệt chính giữa PUT và PATCH là gì?
- **#117** (`Junior`) — Nên trả về mã trạng thái HTTP nào sau khi tạo thành công một tài nguyên?
- **#118** (`Junior`) — Nên dùng mã trạng thái HTTP nào khi yêu cầu hợp lệ nhưng cần xác thực?
- **#119** (`Junior`) — Sự khác biệt giữa 401 Unauthorized và 403 Forbidden là gì?
- **#120** (`Junior`) — Nên trả về mã trạng thái HTTP nào khi không tìm thấy một tài nguyên?
- **#121** (`Junior`) — Nên dùng mã trạng thái HTTP nào khi xác thực dữ liệu thất bại?
- **#122** (`Junior`) — Nguyên tắc REST nào quy định rằng mỗi yêu cầu phải chứa toàn bộ thông tin cần thiết?
- **#123** (`Junior`) — Quy ước đặt tên REST để truy cập một tập hợp tài nguyên là gì?
- **#124** (`Junior`) — Làm thế nào để biểu diễn mối quan hệ giữa các tài nguyên trong một URL REST?
- **#125** (`Junior`) — Tính bất biến (idempotence) trong ngữ cảnh các phương thức HTTP là gì?
- **#126** (`Junior`) — Cách tiếp cận phiên bản hóa API nào là phổ biến và được khuyến nghị nhất?
- **#127** (`Junior`) — HATEOAS trong ngữ cảnh các API REST là gì?
- **#128** (`Junior`) — Làm thế nào để triển khai phân trang trong một API REST?
- **#129** (`Junior`) — Nên trả về mã trạng thái HTTP nào sau khi xóa thành công mà không có nội dung?
- **#130** (`Junior`) — Nên dùng phương thức HTTP nào để kiểm tra sự tồn tại của một tài nguyên mà không lấy nó?
- **#131** (`Junior`) — Nên dùng mã HTTP nào cho rate limiting?
- **#132** (`Junior`) — Làm thế nào để lọc kết quả của một collection trong REST API?
- **#133** (`Junior`) — Nên dùng mã trạng thái HTTP nào khi máy chủ gặp lỗi nội bộ?

---

## Câu hỏi & Câu trả lời nhanh

### #114. Phương thức HTTP nào phù hợp để lấy danh sách tài nguyên?
**Mức độ:** `Junior`

Phương thức GET được dùng để lấy dữ liệu mà không thay đổi trạng thái máy chủ. Nó idempotent và an toàn, nghĩa là có thể được gọi nhiều lần mà không gây tác dụng phụ. GET là phương thức tiêu chuẩn cho mọi thao tác đọc trong REST API.

### #115. Phương thức HTTP nào là idempotent và thay thế hoàn toàn một tài nguyên đã tồn tại?
**Mức độ:** `Junior`

PUT là idempotent và thay thế hoàn toàn tài nguyên tại URL được chỉ định. Khác với PATCH chỉ sửa đổi một phần, PUT yêu cầu gửi biểu diễn đầy đủ của tài nguyên. Tính idempotent nghĩa là gọi PUT nhiều lần với cùng dữ liệu sẽ cho ra cùng một kết quả.

### #116. Sự khác biệt chính giữa PUT và PATCH là gì?
**Mức độ:** `Junior`

PUT thay thế hoàn toàn tài nguyên và yêu cầu gửi tất cả các trường, kể cả những trường không thay đổi. PATCH cho phép chỉ sửa đổi các trường được chỉ định, giúp hiệu quả hơn cho các cập nhật một phần. Ví dụ, để chỉ sửa đổi email của người dùng, PATCH là lựa chọn tốt hơn.

### #117. Nên trả về mã trạng thái HTTP nào sau khi tạo thành công một tài nguyên?
**Mức độ:** `Junior`

Mã 201 Created cho biết một tài nguyên mới đã được tạo thành công. Nó đi kèm với header Location chứa URL của tài nguyên mới. Mã 200 OK quá chung chung, trong khi 204 No Content cho biết thành công mà không có nội dung phản hồi.

### #118. Nên dùng mã trạng thái HTTP nào khi yêu cầu hợp lệ nhưng cần xác thực?
**Mức độ:** `Junior`

Mã 401 Unauthorized cho biết cần xác thực để truy cập tài nguyên. Mặc dù tên gọi như vậy, nó có nghĩa là 'chưa xác thực' chứ không phải 'không được phép'. Mã 403 Forbidden có nghĩa là người dùng đã được xác thực nhưng không có quyền cần thiết.

### #119. Sự khác biệt giữa 401 Unauthorized và 403 Forbidden là gì?
**Mức độ:** `Junior`

Mã 401 có nghĩa là người dùng chưa được xác thực và phải cung cấp credentials hợp lệ. Mã 403 có nghĩa là người dùng đã được xác thực nhưng không có quyền truy cập tài nguyên này. Ví dụ, một người dùng thông thường cố gắng truy cập một endpoint admin sẽ nhận được 403.

### #120. Nên trả về mã trạng thái HTTP nào khi không tìm thấy một tài nguyên?
**Mức độ:** `Junior`

Mã 404 Not Found cho biết tài nguyên được yêu cầu không tồn tại trên máy chủ. Đây là mã chuẩn cho các tài nguyên không tồn tại. Mã 204 No Content nghĩa là thành công nhưng không có nội dung, và 410 Gone nghĩa là tài nguyên đã từng tồn tại nhưng đã bị xóa vĩnh viễn.

### #121. Nên dùng mã trạng thái HTTP nào khi xác thực dữ liệu thất bại?
**Mức độ:** `Junior`

Mã 400 Bad Request cho biết máy chủ không thể xử lý yêu cầu do dữ liệu không hợp lệ hoặc sai định dạng. Đây là mã phù hợp cho các lỗi xác thực phía client. Mã 422 Unprocessable Entity cụ thể hơn nhưng 400 vẫn được dùng phổ biến nhất.

### #122. Nguyên tắc REST nào quy định rằng mỗi yêu cầu phải chứa toàn bộ thông tin cần thiết?
**Mức độ:** `Junior`

Nguyên tắc Stateless nghĩa là máy chủ không lưu giữ bất kỳ thông tin phiên nào giữa các yêu cầu. Mỗi yêu cầu phải chứa toàn bộ dữ liệu cần thiết để xử lý nó, chẳng hạn như token xác thực. Điều này cải thiện khả năng mở rộng và độ tin cậy của REST API.

### #123. Quy ước đặt tên REST để truy cập một tập hợp tài nguyên là gì?
**Mức độ:** `Junior`

Quy ước REST sử dụng tên tài nguyên ở dạng số nhiều cho các tập hợp. Ví dụ, GET /users lấy tất cả người dùng, và GET /users/123 lấy người dùng có ID 123. Quy ước này nhất quán và dễ đoán đối với người dùng API.

### #124. Làm thế nào để biểu diễn mối quan hệ giữa các tài nguyên trong một URL REST?
**Mức độ:** `Junior`

Quy ước REST sử dụng các URL phân cấp để biểu diễn các mối quan hệ. Ví dụ, /users/123/posts lấy tất cả bài viết của người dùng 123. Cách tiếp cận này trực quan và phản ánh cấu trúc dữ liệu. Nó được ưu tiên hơn query parameters cho các mối quan hệ cha-con.

### #125. Tính bất biến (idempotence) trong ngữ cảnh các phương thức HTTP là gì?
**Mức độ:** `Junior`

Tính bất biến có nghĩa là gọi một phương thức nhiều lần với cùng các tham số sẽ tạo ra kết quả giống như gọi một lần. GET, PUT, DELETE là bất biến, nhưng POST thì không vì mỗi lần gọi sẽ tạo một tài nguyên mới. Thuộc tính này quan trọng đối với độ tin cậy và việc xử lý lỗi mạng.

### #126. Cách tiếp cận phiên bản hóa API nào là phổ biến và được khuyến nghị nhất?
**Mức độ:** `Junior`

Phiên bản hóa trong URL là cách tiếp cận phổ biến và dễ thấy nhất. Ví dụ, /api/v1/users và /api/v2/users cho phép duy trì nhiều phiên bản cùng lúc. Nó rõ ràng, dễ kiểm thử và lập tài liệu. Các phương án thay thế như headers hoặc query params kém trực quan hơn đối với các nhà phát triển.

### #127. HATEOAS trong ngữ cảnh các API REST là gì?
**Mức độ:** `Junior`

HATEOAS (Hypermedia As The Engine Of Application State) có nghĩa là các phản hồi bao gồm các liên kết đến những hành động khả thi. Ví dụ, một phản hồi người dùng có thể chứa các liên kết đến các endpoints để chỉnh sửa hoặc xóa người dùng đó. Điều này làm cho API tự mô tả và thuận lợi cho việc khám phá tính năng.

### #128. Làm thế nào để triển khai phân trang trong một API REST?
**Mức độ:** `Junior`

Phân trang thường sử dụng các query params page và limit để kiểm soát số lượng kết quả. Ví dụ, /users?page=2&limit=20 lấy 20 người dùng bắt đầu từ trang 2. Phản hồi nên bao gồm siêu dữ liệu như tổng số và các liên kết đến trang tiếp theo và trang trước.

### #129. Nên trả về mã trạng thái HTTP nào sau khi xóa thành công mà không có nội dung?
**Mức độ:** `Junior`

Mã 204 No Content cho biết thao tác đã thành công nhưng không có nội dung để trả về trong phản hồi. Nó phù hợp với các thao tác DELETE không trả về dữ liệu. Mã 200 OK có thể được sử dụng nếu trả về thông báo xác nhận hoặc tài nguyên đã xóa.

### #130. Nên dùng phương thức HTTP nào để kiểm tra sự tồn tại của một tài nguyên mà không lấy nó?
**Mức độ:** `Junior`

Phương thức HEAD giống hệt GET nhưng chỉ trả về các header mà không có phần thân phản hồi. Nó hữu ích để kiểm tra sự tồn tại của tài nguyên hoặc lấy siêu dữ liệu như kích thước hoặc ngày sửa đổi. Nó hiệu quả vì tiết kiệm băng thông.

### #131. Nên dùng mã HTTP nào cho rate limiting?
**Mức độ:** `Junior`

Mã 429 Too Many Requests cho biết người dùng đã gửi quá nhiều yêu cầu trong một khoảng thời gian nhất định. Phản hồi nên bao gồm header Retry-After cho biết khi nào thử lại. Điều này rất quan trọng để bảo vệ API khỏi việc lạm dụng và đảm bảo sử dụng tài nguyên một cách công bằng.

### #132. Làm thế nào để lọc kết quả của một collection trong REST API?
**Mức độ:** `Junior`

Việc lọc sử dụng query params để chỉ định các tiêu chí. Ví dụ, /users?status=active&role=admin chỉ lấy những người dùng đang hoạt động có vai trò admin. Cách tiếp cận này là tiêu chuẩn, linh hoạt và dễ kiểm thử qua URL. Query params được ưu tiên hơn header cho việc lọc.

### #133. Nên dùng mã trạng thái HTTP nào khi máy chủ gặp lỗi nội bộ?
**Mức độ:** `Junior`

Mã 500 Internal Server Error cho biết một lỗi không mong muốn ở phía máy chủ, chẳng hạn như một ngoại lệ chưa được xử lý hoặc lỗi cơ sở dữ liệu. Không giống các mã 4xx, đây không phải lỗi của client. Điều quan trọng là ghi log các lỗi này để gỡ lỗi mà không để lộ các chi tiết kỹ thuật nhạy cảm cho client.
