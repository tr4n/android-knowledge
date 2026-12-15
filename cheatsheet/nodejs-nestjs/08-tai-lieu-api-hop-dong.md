# 08. Tài liệu API & Hợp đồng

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#154** (`Junior`) — Swagger là gì trong ngữ cảnh NestJS?
- **#155** (`Junior`) — Cần cài đặt gói nào để sử dụng Swagger trong NestJS?
- **#156** (`Junior`) — Cấu hình SwaggerModule ở đâu trong một ứng dụng NestJS?
- **#157** (`Junior`) — Vai trò của decorator @ApiTags() là gì?
- **#158** (`Junior`) — OpenAPI là gì?
- **#159** (`Junior`) — Theo mặc định, đường dẫn nào hiển thị tài liệu Swagger?
- **#160** (`Junior`) — Khi nào sử dụng decorator @ApiProperty() trên một DTO?
- **#161** (`Junior`) — Decorator nào cho phép tài liệu hóa các phản hồi HTTP có thể có?
- **#162** (`Junior`) — Làm thế nào để tài liệu hóa một query parameter?
- **#163** (`Junior`) — Sự khác biệt giữa @ApiParam() và @ApiQuery() là gì?
- **#164** (`Junior`) — Làm thế nào để thêm mô tả toàn cục vào tài liệu Swagger?
- **#165** (`Junior`) — Lợi ích chính của việc dùng Swagger để tài liệu hóa một API là gì?
- **#166** (`Junior`) — Làm thế nào để biến một thuộc tính thành tùy chọn trong tài liệu Swagger?
- **#167** (`Junior`) — Decorator @ApiBody() cho phép làm gì?
- **#168** (`Junior`) — Làm thế nào để đánh phiên bản một API trong NestJS với Swagger?
- **#169** (`Junior`) — Sự khác biệt giữa OpenAPI 2.0 và OpenAPI 3.0 là gì?
- **#170** (`Junior`) — Làm thế nào để tài liệu hóa xác thực trong Swagger?
- **#171** (`Junior`) — API contract trong phát triển backend là gì?
- **#172** (`Junior`) — Làm thế nào để xuất đặc tả OpenAPI ra một file JSON?
- **#173** (`Junior`) — Lợi ích của việc dùng Postman với một đặc tả OpenAPI là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #154. Swagger là gì trong ngữ cảnh NestJS?
**Mức độ:** `Junior`

Swagger là một công cụ tự động tạo tài liệu REST API tương tác bằng cách phân tích các decorator của NestJS. Tài liệu này cho phép bạn trực quan hóa và kiểm thử các endpoint trực tiếp từ một giao diện web truy cập qua /api. Cần cài đặt gói @nestjs/swagger và cấu hình SwaggerModule trong main.ts để sử dụng nó.

### #155. Cần cài đặt gói nào để sử dụng Swagger trong NestJS?
**Mức độ:** `Junior`

Gói @nestjs/swagger là thư viện chính thức để tích hợp Swagger vào ứng dụng NestJS. Bạn cũng cần cài đặt swagger-ui-express, gói cung cấp giao diện web tương tác. Hai gói này phối hợp với nhau để tạo tài liệu OpenAPI và hiển thị nó trên trình duyệt.

### #156. Cấu hình SwaggerModule ở đâu trong một ứng dụng NestJS?
**Mức độ:** `Junior`

SwaggerModule được cấu hình trong file main.ts sau khi tạo ứng dụng NestJS bằng NestFactory.create(). Phương thức SwaggerModule.setup() nhận ba tham số: đường dẫn tài liệu, instance của ứng dụng và document được tạo bởi createDocument(). Việc cấu hình này phải được thực hiện trước app.listen() để tài liệu có thể truy cập được khi khởi động.

### #157. Vai trò của decorator @ApiTags() là gì?
**Mức độ:** `Junior`

Decorator @ApiTags() nhóm các endpoint của một controller dưới một danh mục trong tài liệu Swagger. Điều này cải thiện việc tổ chức bằng cách tạo các phần riêng biệt cho các miền chức năng khác nhau. Ví dụ, @ApiTags('users') nhóm tất cả các route liên quan đến người dùng, giúp việc điều hướng trong tài liệu dễ dàng hơn.

### #158. OpenAPI là gì?
**Mức độ:** `Junior`

OpenAPI là một đặc tả chuẩn để mô tả các REST API theo cách có cấu trúc và máy có thể đọc được. Đặc tả này định nghĩa định dạng JSON hoặc YAML để tài liệu hóa các endpoint, tham số, phản hồi và schema dữ liệu. Swagger là một bộ công cụ triển khai đặc tả OpenAPI này để tạo và trực quan hóa tài liệu.

### #159. Theo mặc định, đường dẫn nào hiển thị tài liệu Swagger?
**Mức độ:** `Junior`

Đường dẫn mặc định để truy cập tài liệu Swagger được định nghĩa khi gọi SwaggerModule.setup(). Mặc dù có thể tùy chỉnh, quy ước phổ biến là sử dụng /api hoặc /api-docs. Đường dẫn này đóng vai trò là điểm vào giao diện tương tác nơi các lập trình viên có thể xem và kiểm thử tất cả các endpoint của ứng dụng.

### #160. Khi nào sử dụng decorator @ApiProperty() trên một DTO?
**Mức độ:** `Junior`

Decorator @ApiProperty() nên được sử dụng trên mỗi thuộc tính của DTO để làm phong phú tài liệu Swagger bằng metadata. Nó cho phép chỉ định kiểu, mô tả, ví dụ và các ràng buộc xác thực. Không có decorator này, các thuộc tính vẫn xuất hiện trong tài liệu nhưng không có thông tin chi tiết, khiến API khó hiểu hơn đối với người dùng.

### #161. Decorator nào cho phép tài liệu hóa các phản hồi HTTP có thể có?
**Mức độ:** `Junior`

Decorator @ApiResponse() tài liệu hóa các mã trạng thái HTTP khác nhau mà một endpoint có thể trả về. Nó nhận các tham số là mã trạng thái, mô tả và tùy chọn kiểu dữ liệu được trả về. Sử dụng @ApiResponse() cho các mã 200, 400, 401, 404, 500 giúp client API hiểu các phản hồi có thể có và xử lý lỗi đúng cách.

### #162. Làm thế nào để tài liệu hóa một query parameter?
**Mức độ:** `Junior`

Decorator @ApiQuery() cho phép tài liệu hóa các query parameter được truyền trong URL sau dấu hỏi. Nó chỉ định tên, kiểu, tham số là bắt buộc hay tùy chọn, và có thể bao gồm mô tả cùng ví dụ. Điều này giúp các lập trình viên hiểu cách lọc hoặc phân trang kết quả từ một endpoint GET.

### #163. Sự khác biệt giữa @ApiParam() và @ApiQuery() là gì?
**Mức độ:** `Junior`

@ApiParam() tài liệu hóa các path parameter được đưa trực tiếp vào URL như /users/:id, trong khi @ApiQuery() tài liệu hóa các query parameter được thêm sau dấu hỏi như /users?role=admin. Path parameter thường là bắt buộc và xác định một tài nguyên, còn query parameter là tùy chọn và dùng để lọc hoặc thay đổi hành vi.

### #164. Làm thế nào để thêm mô tả toàn cục vào tài liệu Swagger?
**Mức độ:** `Junior`

Phương thức DocumentBuilder cho phép cấu hình metadata toàn cục của tài liệu. Các phương thức setTitle(), setDescription(), setVersion() và addTag() lần lượt định nghĩa tiêu đề, mô tả chung, phiên bản API và các danh mục. Thông tin này xuất hiện ở đầu trang Swagger và giúp hiểu bối cảnh tổng thể của API.

### #165. Lợi ích chính của việc dùng Swagger để tài liệu hóa một API là gì?
**Mức độ:** `Junior`

Swagger tự động tạo tài liệu luôn cập nhật bằng cách phân tích mã nguồn, qua đó loại bỏ nguy cơ tài liệu trở nên lỗi thời. Khác với tài liệu thủ công cần cập nhật liên tục, Swagger luôn phản ánh trạng thái hiện tại của API. Ngoài ra, giao diện tương tác cho phép kiểm thử các endpoint mà không cần công cụ bên ngoài như Postman, đẩy nhanh quá trình phát triển và cộng tác.

### #166. Làm thế nào để biến một thuộc tính thành tùy chọn trong tài liệu Swagger?
**Mức độ:** `Junior`

Decorator @ApiPropertyOptional() đánh dấu rõ ràng một thuộc tính là tùy chọn trong tài liệu Swagger. Ngoài ra, bạn có thể dùng @ApiProperty với tùy chọn required: false. Sự phân biệt này quan trọng vì nó cho client API biết rằng thuộc tính có thể được bỏ qua trong các request mà không gây lỗi xác thực.

### #167. Decorator @ApiBody() cho phép làm gì?
**Mức độ:** `Junior`

Decorator @ApiBody() chỉ định schema của body request cho các phương thức POST, PUT hoặc PATCH. Nó thường tham chiếu đến một DTO định nghĩa cấu trúc dữ liệu mong đợi. Điều này cho phép Swagger tạo một ví dụ payload và xác thực rằng client gửi đúng dữ liệu, qua đó cải thiện chất lượng tài liệu.

### #168. Làm thế nào để đánh phiên bản một API trong NestJS với Swagger?
**Mức độ:** `Junior`

NestJS hỗ trợ đánh phiên bản qua enableVersioning() trong main.ts với các chiến lược khác nhau (URI, Header, Media Type). Đối với Swagger, bạn có thể tạo nhiều document với DocumentBuilder bằng cách lọc các controller theo phiên bản. Phương thức setVersion() của DocumentBuilder chỉ định phiên bản được hiển thị. Cách tiếp cận này tạo các tài liệu riêng biệt cho /api/v1 và /api/v2.

### #169. Sự khác biệt giữa OpenAPI 2.0 và OpenAPI 3.0 là gì?
**Mức độ:** `Junior`

OpenAPI 3.0 giới thiệu nhiều cải tiến so với phiên bản 2.0 (còn gọi là Swagger Spec). Những khác biệt chính bao gồm cấu trúc tốt hơn cho ví dụ, hỗ trợ nhiều server, các component tái sử dụng linh hoạt hơn, và callback cho webhook. OpenAPI 3.0 là tiêu chuẩn được khuyến nghị hiện nay, được hỗ trợ tốt hơn bởi các công cụ hiện đại như @nestjs/swagger.

### #170. Làm thế nào để tài liệu hóa xác thực trong Swagger?
**Mức độ:** `Junior`

Decorator @ApiBearerAuth() cho biết một endpoint yêu cầu xác thực bằng token Bearer. Trước tiên bạn phải cấu hình bảo mật toàn cục bằng addBearerAuth() trong DocumentBuilder. Điều này thêm một nút Authorize trong giao diện Swagger cho phép nhập token JWT, sau đó token này sẽ tự động được đưa vào các request kiểm thử.

### #171. API contract trong phát triển backend là gì?
**Mức độ:** `Junior`

API contract là một thỏa thuận chính thức giữa backend và frontend, định nghĩa chính xác các endpoint, tham số, định dạng phản hồi và mã lỗi. Hợp đồng này có thể được hình thức hóa bằng OpenAPI và cho phép các nhóm làm việc song song mà không gặp bất ngờ. Các thay đổi hợp đồng phải được đánh phiên bản và thông báo để tránh breaking change.

### #172. Làm thế nào để xuất đặc tả OpenAPI ra một file JSON?
**Mức độ:** `Junior`

SwaggerModule.createDocument() trả về một đối tượng đại diện cho toàn bộ đặc tả OpenAPI. Chỉ cần tuần tự hóa đối tượng này sang JSON bằng JSON.stringify() và ghi vào một file bằng fs.writeFileSync(). File swagger.json này sau đó có thể được chia sẻ với các nhóm frontend, dùng để tạo client API, hoặc lưu trữ trong một hệ thống quản lý phiên bản API.

### #173. Lợi ích của việc dùng Postman với một đặc tả OpenAPI là gì?
**Mức độ:** `Junior`

Postman có thể nhập trực tiếp một file OpenAPI (swagger.json) để tự động tạo một collection các request được cấu hình sẵn với tất cả endpoint, tham số và ví dụ. Điều này loại bỏ việc nhập thủ công từng route và đảm bảo các bài kiểm thử Postman luôn đồng bộ với API đã được tài liệu hóa. Nhờ đó, các nhóm có thể chia sẻ những collection luôn được cập nhật.
