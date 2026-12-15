# 09. Xử lý lỗi

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#174** (`Junior`) — Exception filter trong NestJS là gì?
- **#175** (`Junior`) — Nên dùng lớp NestJS nào để trả về lỗi HTTP 404?
- **#176** (`Junior`) — Làm thế nào để tạo một HttpException tùy chỉnh trong NestJS?
- **#177** (`Junior`) — Đặt decorator @Catch ở đâu cho một exception filter global?
- **#178** (`Junior`) — Phương thức nào phải được triển khai trong một exception filter tùy chỉnh?
- **#179** (`Junior`) — Mã trạng thái HTTP mặc định cho BadRequestException là gì?
- **#180** (`Junior`) — Lợi ích chính của việc sử dụng một exception filter global là gì?
- **#181** (`Junior`) — Làm thế nào để đăng ký một exception filter global trong NestJS?
- **#182** (`Junior`) — Nên dùng exception nào cho lỗi xác thực?
- **#183** (`Junior`) — Làm thế nào để tùy chỉnh thông báo lỗi của một HttpException?
- **#184** (`Junior`) — Sự khác biệt giữa UnauthorizedException và ForbiddenException là gì?
- **#185** (`Junior`) — Làm thế nào để ghi log lỗi trong một exception filter?
- **#186** (`Junior`) — Sử dụng decorator nào để áp dụng filter cho một controller cụ thể?
- **#187** (`Junior`) — Làm thế nào để truy cập phản hồi HTTP trong một exception filter?
- **#188** (`Junior`) — Nên ưu tiên định dạng phản hồi nào cho lỗi trong REST API?
- **#189** (`Junior`) — Làm thế nào để xử lý lỗi xác thực với class-validator trong NestJS?
- **#190** (`Junior`) — Khi nào nên sử dụng exception filter ở cấp controller thay vì global?
- **#191** (`Junior`) — Làm thế nào để tránh để lộ chi tiết lỗi nội bộ trong môi trường production?
- **#192** (`Junior`) — Làm thế nào để kiểm thử một exception filter trong NestJS?
- **#193** (`Junior`) — Đâu là phương pháp tốt nhất để xử lý các lỗi cơ sở dữ liệu?

---

## Câu hỏi & Câu trả lời nhanh

### #174. Exception filter trong NestJS là gì?
**Mức độ:** `Junior`

Exception filter là một thành phần NestJS chặn các exception được ném ra trong ứng dụng và chuyển đổi chúng thành các phản hồi HTTP phù hợp. Nó tập trung hóa việc xử lý lỗi và tránh trùng lặp mã bằng cách áp dụng logic chung cho tất cả các exception. Filter có thể là global, áp dụng cho một controller cụ thể hoặc một route cụ thể tùy theo nhu cầu.

### #175. Nên dùng lớp NestJS nào để trả về lỗi HTTP 404?
**Mức độ:** `Junior`

NotFoundException là lớp NestJS tiêu chuẩn để trả về lỗi 404 (Not Found). Nó kế thừa từ HttpException và tự động cấu hình mã trạng thái HTTP phù hợp. Exception này lý tưởng khi một tài nguyên được yêu cầu không tồn tại trong cơ sở dữ liệu. NestJS cung cấp các lớp chuyên dụng cho mỗi loại lỗi HTTP phổ biến để đơn giản hóa việc phát triển.

### #176. Làm thế nào để tạo một HttpException tùy chỉnh trong NestJS?
**Mức độ:** `Junior`

Để tạo một exception tùy chỉnh, bạn cần kế thừa lớp HttpException bằng cách gọi super với thông báo lỗi và mã trạng thái HTTP. Cách tiếp cận này cho phép định nghĩa các exception nghiệp vụ riêng cho ứng dụng trong khi vẫn tuân thủ các quy ước của NestJS. Các exception tùy chỉnh giúp việc bảo trì dễ dàng hơn và làm cho mã rõ ràng hơn bằng cách đặt tên có ý nghĩa cho các tình huống lỗi khác nhau.

### #177. Đặt decorator @Catch ở đâu cho một exception filter global?
**Mức độ:** `Junior`

Decorator @Catch không có tham số phải được đặt phía trên lớp filter để bắt tất cả các exception. Cấu hình này tạo ra một filter global chặn mọi lỗi của ứng dụng, cho dù là kiểu HttpException hay lỗi JavaScript gốc. Một filter global thường được đăng ký trong tệp main.ts bằng app.useGlobalFilters để bao phủ toàn bộ ứng dụng.

### #178. Phương thức nào phải được triển khai trong một exception filter tùy chỉnh?
**Mức độ:** `Junior`

Phương thức catch là bắt buộc trong một exception filter vì nó định nghĩa logic xử lý exception. Phương thức này nhận hai tham số: exception được ném ra và execution context cho phép truy cập vào request và response HTTP. Chính trong phương thức này, lập trình viên định nghĩa cách chuyển đổi exception thành một response phù hợp cho client.

### #179. Mã trạng thái HTTP mặc định cho BadRequestException là gì?
**Mức độ:** `Junior`

BadRequestException tự động trả về mã 400, cho biết rằng request được client gửi là không hợp lệ hoặc sai định dạng. Exception này thường được sử dụng trong quá trình xác thực dữ liệu đầu vào, ví dụ khi các tham số không khớp với schema mong đợi. Mã 400 thuộc về các lỗi của client và báo hiệu rõ ràng rằng vấn đề đến từ request chứ không phải từ server.

### #180. Lợi ích chính của việc sử dụng một exception filter global là gì?
**Mức độ:** `Junior`

Một exception filter global tập trung hóa logic xử lý lỗi vào một thành phần duy nhất có thể tái sử dụng cho toàn bộ ứng dụng. Cách tiếp cận này tránh trùng lặp mã trong từng controller và đảm bảo tính nhất quán trong định dạng phản hồi lỗi. Filter global cũng chặn các exception chưa được xử lý, giúp cải thiện độ bền vững của ứng dụng bằng cách tránh sự cố và luôn trả về một phản hồi phù hợp cho client.

### #181. Làm thế nào để đăng ký một exception filter global trong NestJS?
**Mức độ:** `Junior`

Để đăng ký một filter global, cần sử dụng app.useGlobalFilters trong file main.ts bằng cách truyền vào một instance của filter tùy chỉnh. Phương pháp này cấu hình filter ở cấp độ toàn bộ ứng dụng trước khi khởi động server. Việc đăng ký trong main.ts đảm bảo rằng tất cả các route và controller đều được hưởng lợi từ filter mà không cần cấu hình thêm trong mỗi module.

### #182. Nên dùng exception nào cho lỗi xác thực?
**Mức độ:** `Junior`

UnauthorizedException trả về mã HTTP 401 cho biết người dùng phải xác thực để truy cập tài nguyên. Exception này phù hợp khi credentials bị thiếu, không hợp lệ hoặc đã hết hạn. Nó khác với ForbiddenException được dùng khi người dùng đã được xác thực nhưng thiếu quyền cần thiết. Mã 401 thường kích hoạt chuyển hướng đến trang đăng nhập ở phía client.

### #183. Làm thế nào để tùy chỉnh thông báo lỗi của một HttpException?
**Mức độ:** `Junior`

Thông báo lỗi được truyền vào làm tham số đầu tiên của constructor khi tạo exception. Thông báo này sẽ được đưa vào phản hồi JSON trả về cho client. Nên cung cấp các thông báo rõ ràng và đầy đủ thông tin giúp lập trình viên frontend hoặc người dùng hiểu được vấn đề. Thông báo có thể là một chuỗi đơn giản hoặc một đối tượng phức tạp chứa nhiều trường cho các chi tiết bổ sung.

### #184. Sự khác biệt giữa UnauthorizedException và ForbiddenException là gì?
**Mức độ:** `Junior`

UnauthorizedException (401) có nghĩa là người dùng chưa được xác thực và phải đăng nhập, trong khi ForbiddenException (403) cho biết người dùng đã được xác thực nhưng thiếu quyền truy cập tài nguyên. Ví dụ, 401 được dùng khi token JWT bị thiếu hoặc hết hạn, và 403 khi một người dùng thông thường cố gắng truy cập route quản trị viên. Sự phân biệt này giúp client xử lý đúng cả hai tình huống.

### #185. Làm thế nào để ghi log lỗi trong một exception filter?
**Mức độ:** `Junior`

Cần inject service Logger của NestJS vào constructor của filter và sử dụng nó trong method catch để ghi lại chi tiết lỗi. Việc ghi log cho phép theo dõi các vấn đề trong môi trường production và tạo điều kiện thuận lợi cho việc debug. Logger nên được sử dụng phù hợp theo mức độ nghiêm trọng: error cho các exception nghiêm trọng, warn cho các vấn đề không chặn. Nên đưa vào thông tin ngữ cảnh như URL của request và timestamp.

### #186. Sử dụng decorator nào để áp dụng filter cho một controller cụ thể?
**Mức độ:** `Junior`

Decorator @UseFilters cho phép áp dụng một exception filter cho toàn bộ controller hoặc một route cụ thể. Cách tiếp cận này hữu ích khi một số phần của ứng dụng yêu cầu xử lý lỗi khác với hành vi global. Đặt @UseFilters ở cấp controller sẽ áp dụng filter cho tất cả các route của nó, trong khi đặt ở cấp phương thức sẽ giới hạn việc áp dụng chỉ cho route đó.

### #187. Làm thế nào để truy cập phản hồi HTTP trong một exception filter?
**Mức độ:** `Junior`

Cần lấy phản hồi qua host.switchToHttp().getResponse() trong đó host là execution context được truyền vào phương thức catch. Phương thức này trả về đối tượng response của Express hoặc Fastify tùy thuộc vào framework HTTP được sử dụng. Với đối tượng này, có thể đặt status code bằng status() và gửi nội dung phản hồi bằng json(). Việc truy cập context HTTP cũng cho phép lấy request để thu thập thông tin bổ sung.

### #188. Nên ưu tiên định dạng phản hồi nào cho lỗi trong REST API?
**Mức độ:** `Junior`

Một đối tượng JSON có cấu trúc với statusCode, message và timestamp là định dạng tiêu chuẩn cho lỗi REST. Cấu trúc nhất quán này giúp dễ dàng xử lý phía client và gỡ lỗi. Nên thêm các trường bổ sung như path cho URL của request hoặc error cho loại lỗi. Sự nhất quán về định dạng giữa tất cả các lỗi cho phép client xử lý phản hồi một cách đồng nhất với một trình xử lý lỗi tập trung duy nhất.

### #189. Làm thế nào để xử lý lỗi xác thực với class-validator trong NestJS?
**Mức độ:** `Junior`

NestJS tự động ném ra một BadRequestException khi các validation của class-validator thất bại trong một DTO. ValidationPipe tích hợp sẵn chuyển đổi các lỗi xác thực thành một exception HTTP với một message chi tiết các trường không hợp lệ. Sự tích hợp tự động này giúp tránh viết mã xác thực thủ công trong từng controller. Có thể tùy chỉnh hành vi của ValidationPipe để điều chỉnh định dạng thông báo lỗi phù hợp với nhu cầu của ứng dụng.

### #190. Khi nào nên sử dụng exception filter ở cấp controller thay vì global?
**Mức độ:** `Junior`

Filter ở cấp controller phù hợp khi một phần cụ thể của ứng dụng yêu cầu xử lý lỗi khác với phần còn lại. Ví dụ, một controller thanh toán có thể cần ghi log lỗi theo cách khác hoặc trả về một định dạng phản hồi cụ thể vì lý do tuân thủ. Cách tiếp cận này cho phép kết hợp một filter global cho các trường hợp chuẩn với các filter chuyên biệt cho các trường hợp đặc biệt trong khi vẫn giữ cho mã được tổ chức gọn gàng.

### #191. Làm thế nào để tránh để lộ chi tiết lỗi nội bộ trong môi trường production?
**Mức độ:** `Junior`

Cần kiểm tra môi trường trong filter và trả về một thông báo chung trong production trong khi ghi log đầy đủ chi tiết. Thực hành bảo mật này ngăn việc tiết lộ thông tin nhạy cảm như đường dẫn tệp, tên bảng cơ sở dữ liệu hoặc stack trace. Trong môi trường phát triển, việc hiển thị tất cả chi tiết rất hữu ích để hỗ trợ gỡ lỗi, nhưng trong production một thông báo đơn giản như lỗi máy chủ nội bộ là đủ cho người dùng cuối.

### #192. Làm thế nào để kiểm thử một exception filter trong NestJS?
**Mức độ:** `Junior`

Tạo một instance của filter và gọi phương thức catch của nó với một exception được mock và một ngữ cảnh được mô phỏng cho phép kiểm thử hành vi của nó một cách độc lập. Các bài kiểm thử cần xác minh rằng filter trả về đúng mã trạng thái HTTP, đúng định dạng phản hồi và rằng logger được gọi như mong đợi. Điều quan trọng là kiểm thử các loại exception khác nhau và xác minh rằng filter xử lý đúng các trường hợp biên như exception không có thông báo hoặc có các đối tượng phức tạp.

### #193. Đâu là phương pháp tốt nhất để xử lý các lỗi cơ sở dữ liệu?
**Mức độ:** `Junior`

Bắt các lỗi cơ sở dữ liệu trong service và chuyển đổi chúng thành các exception nghiệp vụ phù hợp sẽ cải thiện việc tách biệt các mối quan tâm. Ví dụ, một lỗi khóa duy nhất nên trở thành ConflictException, một tài nguyên không tồn tại trở thành NotFoundException. Việc chuyển đổi này trong service giúp controller đơn giản và cho phép filter xử lý đồng nhất tất cả các exception HTTP. Để lộ trực tiếp các lỗi cơ sở dữ liệu sẽ tiết lộ chi tiết nội bộ và làm phức tạp việc xử lý ở phía client.
