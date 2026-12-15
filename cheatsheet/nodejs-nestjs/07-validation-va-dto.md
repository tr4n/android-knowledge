# 07. Validation và DTO

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#134** (`Junior`) — DTO (Data Transfer Object) trong NestJS là gì?
- **#135** (`Junior`) — Package nào cho phép thêm các ràng buộc xác thực vào DTO?
- **#136** (`Junior`) — Decorator nào xác thực rằng một thuộc tính là một chuỗi?
- **#137** (`Junior`) — ValidationPipe nên được cấu hình ở đâu để xác thực tất cả các route của ứng dụng?
- **#138** (`Junior`) — Decorator nào xác thực rằng một trường không rỗng?
- **#139** (`Junior`) — Decorator nào xác thực rằng một thuộc tính là một email hợp lệ?
- **#140** (`Junior`) — Khi nào nên dùng @IsOptional() trên một thuộc tính của DTO?
- **#141** (`Junior`) — Tùy chọn whitelist trong cấu hình ValidationPipe làm gì?
- **#142** (`Junior`) — Package nào cho phép chuyển đổi dữ liệu đến thành các instance của lớp?
- **#143** (`Junior`) — Mục đích của tùy chọn transform trong ValidationPipe là gì?
- **#144** (`Junior`) — Làm thế nào để xác thực rằng một số nằm giữa hai giá trị?
- **#145** (`Junior`) — Decorator nào xác thực một đối tượng lồng nhau (nested) trong DTO?
- **#146** (`Junior`) — Làm thế nào để xác thực từng phần tử của một mảng trong DTO?
- **#147** (`Junior`) — Sự khác biệt giữa @Type và @Transform của class-transformer là gì?
- **#148** (`Junior`) — Tại sao nên dùng forbidNonWhitelisted cùng với whitelist trong ValidationPipe?
- **#149** (`Junior`) — Làm thế nào để tạo một custom validator trong NestJS?
- **#150** (`Junior`) — Decorator nào chuyển đổi một chuỗi thành chữ thường trước khi xác thực?
- **#151** (`Junior`) — Làm thế nào để ngăn chặn việc tiêm HTML độc hại vào các trường văn bản?
- **#152** (`Junior`) — Phương pháp tốt nhất để xác thực một ngày trong DTO là gì?
- **#153** (`Junior`) — Làm thế nào để xử lý các quy tắc xác thực khác nhau dựa trên ngữ cảnh (tạo mới và cập nhật)?

---

## Câu hỏi & Câu trả lời nhanh

### #134. DTO (Data Transfer Object) trong NestJS là gì?
**Mức độ:** `Junior`

DTO là một lớp TypeScript định nghĩa cấu trúc của dữ liệu được truyền giữa client và server. Nó hoạt động như một hợp đồng dữ liệu và cho phép tự động xác thực đầu vào bằng các decorator như @IsString hoặc @IsNumber. DTO cải thiện bảo mật bằng cách lọc các thuộc tính không được phép và giúp việc bảo trì mã dễ dàng hơn.

### #135. Package nào cho phép thêm các ràng buộc xác thực vào DTO?
**Mức độ:** `Junior`

Package class-validator cung cấp các decorator xác thực như @IsString, @IsEmail, @Min, @Max cho phép định nghĩa các quy tắc xác thực trên các thuộc tính của DTO. Nó hoạt động cùng với ValidationPipe để tự động xác thực dữ liệu đến. Package này được sử dụng rộng rãi trong hệ sinh thái NestJS để đảm bảo tính toàn vẹn của dữ liệu.

### #136. Decorator nào xác thực rằng một thuộc tính là một chuỗi?
**Mức độ:** `Junior`

Decorator @IsString xác minh rằng một thuộc tính có kiểu string. Nó được áp dụng trực tiếp lên thuộc tính của DTO và tự động từ chối bất kỳ giá trị nào không phải là chuỗi. Decorator này là một trong những decorator được sử dụng phổ biến nhất vì nó bao quát một trường hợp xác thực rất thường gặp trong các REST API.

### #137. ValidationPipe nên được cấu hình ở đâu để xác thực tất cả các route của ứng dụng?
**Mức độ:** `Junior`

ValidationPipe phải được đăng ký toàn cục trong file main.ts với app.useGlobalPipes để tự động áp dụng cho tất cả các route. Cấu hình tập trung này tránh việc lặp lại pipe trên mỗi controller hoặc route. Có thể tùy chỉnh hành vi bằng các tùy chọn như whitelist, forbidNonWhitelisted hoặc transform.

### #138. Decorator nào xác thực rằng một trường không rỗng?
**Mức độ:** `Junior`

Decorator @IsNotEmpty xác minh rằng một thuộc tính không rỗng, null hoặc undefined. Nó rất cần thiết cho các trường bắt buộc trong các DTO tạo mới hoặc cập nhật. Decorator này từ chối các chuỗi rỗng, mảng rỗng và giá trị null, đảm bảo dữ liệu bắt buộc tồn tại trước khi xử lý.

### #139. Decorator nào xác thực rằng một thuộc tính là một email hợp lệ?
**Mức độ:** `Junior`

Decorator @IsEmail xác minh rằng thuộc tính khớp với định dạng của một địa chỉ email hợp lệ theo các tiêu chuẩn RFC. Nó chấp nhận các tùy chọn để tùy chỉnh việc xác thực, chẳng hạn như allow_display_name hoặc require_tld. Decorator này rất cần thiết cho các biểu mẫu đăng ký và đăng nhập nhằm đảm bảo chất lượng dữ liệu người dùng.

### #140. Khi nào nên dùng @IsOptional() trên một thuộc tính của DTO?
**Mức độ:** `Junior`

Decorator @IsOptional đánh dấu một thuộc tính là tùy chọn, nghĩa là nó có thể vắng mặt hoặc undefined mà không gây ra lỗi xác thực. Nếu thuộc tính có mặt, các decorator xác thực khác được áp dụng bình thường. Decorator này rất cần thiết cho các DTO cập nhật một phần hoặc các trường biểu mẫu không bắt buộc.

### #141. Tùy chọn whitelist trong cấu hình ValidationPipe làm gì?
**Mức độ:** `Junior`

Tùy chọn whitelist tự động loại bỏ tất cả các thuộc tính không được decorate trong DTO, qua đó bảo vệ ứng dụng khỏi các cuộc tấn công tiêm thuộc tính không được phép. Tính năng này ngăn người dùng độc hại gửi các trường bổ sung có thể làm thay đổi hành vi của ứng dụng. Kết hợp whitelist với forbidNonWhitelisted còn từ chối request kèm theo một lỗi rõ ràng.

### #142. Package nào cho phép chuyển đổi dữ liệu đến thành các instance của lớp?
**Mức độ:** `Junior`

Package class-transformer chuyển đổi các đối tượng JavaScript thuần (plain) thành các instance của lớp TypeScript và ngược lại. Nó rất cần thiết để chuyển đổi dữ liệu JSON đến thành các instance DTO, cho phép sử dụng các phương thức của lớp và xác thực bằng class-validator. Nó cung cấp các decorator như @Type, @Exclude hoặc @Expose để kiểm soát quá trình chuyển đổi một cách chi tiết.

### #143. Mục đích của tùy chọn transform trong ValidationPipe là gì?
**Mức độ:** `Junior`

Tùy chọn transform kích hoạt việc tự động chuyển đổi dữ liệu đến thành các instance của lớp DTO được chỉ định, sử dụng class-transformer. Nếu không có tùy chọn này, các tham số vẫn là các đối tượng JavaScript thuần ngay cả khi kiểu được khai báo là một lớp. Việc chuyển đổi này cho phép sử dụng các phương thức của lớp DTO và đảm bảo các kiểu nguyên thủy được chuyển đổi đúng cách.

### #144. Làm thế nào để xác thực rằng một số nằm giữa hai giá trị?
**Mức độ:** `Junior`

Các decorator @Min và @Max lần lượt định nghĩa giá trị tối thiểu và tối đa được chấp nhận cho một thuộc tính số. Chúng phải được kết hợp trên cùng một thuộc tính để tạo ra một khoảng giá trị hợp lệ. Các decorator này thường được dùng để xác thực tuổi, số lượng, phần trăm hoặc bất kỳ số nào khác với các ràng buộc nghiệp vụ cụ thể.

### #145. Decorator nào xác thực một đối tượng lồng nhau (nested) trong DTO?
**Mức độ:** `Junior`

Decorator @ValidateNested cho biết rằng thuộc tính chứa một đối tượng cũng phải được xác thực theo DTO riêng của nó. Nó phải được kết hợp với @Type để chỉ định lớp của đối tượng con. Cách tiếp cận này cho phép tạo các cấu trúc xác thực phức tạp và phân cấp, chẳng hạn như xác thực một địa chỉ đầy đủ trong một DTO người dùng.

### #146. Làm thế nào để xác thực từng phần tử của một mảng trong DTO?
**Mức độ:** `Junior`

Decorator @IsArray xác minh rằng thuộc tính là một mảng, trong khi tùy chọn each áp dụng các xác thực khác cho từng phần tử của mảng một cách riêng lẻ. Ví dụ, @IsString với each: true xác thực rằng mỗi phần tử là một chuỗi. Sự kết hợp này rất cần thiết để xác thực danh sách email, tag hoặc bất kỳ mảng giá trị nào khác có các ràng buộc cụ thể.

### #147. Sự khác biệt giữa @Type và @Transform của class-transformer là gì?
**Mức độ:** `Junior`

Decorator @Type chỉ định kiểu lớp đích cho việc chuyển đổi tự động, hữu ích cho các đối tượng lồng nhau hoặc ngày tháng. Decorator @Transform áp dụng một hàm chuyển đổi tùy chỉnh để thao tác giá trị trước hoặc sau khi chuyển đổi. @Type mang tính khai báo và đơn giản cho các trường hợp tiêu chuẩn, trong khi @Transform cung cấp toàn quyền kiểm soát cho các chuyển đổi phức tạp hoặc đặc thù.

### #148. Tại sao nên dùng forbidNonWhitelisted cùng với whitelist trong ValidationPipe?
**Mức độ:** `Junior`

Tùy chọn forbidNonWhitelisted bổ sung cho whitelist bằng cách từ chối một cách rõ ràng các request chứa thuộc tính không được phép với lỗi HTTP 400, thay vì chỉ đơn giản bỏ qua chúng. Cách tiếp cận nghiêm ngặt này ngay lập tức thông báo cho client rằng nó đang gửi dữ liệu không hợp lệ, giúp việc gỡ lỗi dễ dàng hơn và tăng cường bảo mật. Nó đặc biệt hữu ích trong quá trình phát triển để phát hiện các lỗi tích hợp frontend.

### #149. Làm thế nào để tạo một custom validator trong NestJS?
**Mức độ:** `Junior`

Để tạo một custom validator, hãy triển khai interface ValidatorConstraintInterface với một phương thức validate chứa logic xác thực, sau đó dùng decorator @ValidatorConstraint. Validator sau đó được áp dụng thông qua decorator @Validate trên thuộc tính của DTO. Cách tiếp cận này cho phép tạo các xác thực nghiệp vụ phức tạp như kiểm tra tính duy nhất của email trong cơ sở dữ liệu hoặc xác thực các định dạng cụ thể.

### #150. Decorator nào chuyển đổi một chuỗi thành chữ thường trước khi xác thực?
**Mức độ:** `Junior`

Decorator @Transform của class-transformer áp dụng một phép chuyển đổi tùy chỉnh với một hàm lambda. Để chuyển thành chữ thường, hãy dùng @Transform bằng cách truyền vào một hàm áp dụng toLowerCase trên giá trị. Cách tiếp cận này hữu ích để chuẩn hóa email hoặc username trước khi xác thực và lưu trữ, qua đó tránh các bản trùng lặp do phân biệt chữ hoa chữ thường.

### #151. Làm thế nào để ngăn chặn việc tiêm HTML độc hại vào các trường văn bản?
**Mức độ:** `Junior`

Để ngăn chặn việc tiêm HTML, hãy làm sạch (sanitize) đầu vào của người dùng bằng cách loại bỏ hoặc escape các thẻ HTML. Điều này có thể được thực hiện với @Transform và một thư viện như sanitize-html hoặc bằng cách tạo một custom validator. Việc làm sạch phải được kết hợp với việc xác thực nghiêm ngặt các định dạng mong đợi. Nên áp dụng biện pháp bảo vệ này cho tất cả các trường văn bản tự do được hiển thị công khai.

### #152. Phương pháp tốt nhất để xác thực một ngày trong DTO là gì?
**Mức độ:** `Junior`

Để xác thực một ngày, hãy kết hợp @IsDateString để xác minh định dạng ISO 8601 với @Type để chuyển chuỗi thành một đối tượng Date. Decorator @IsDate sau đó có thể được dùng sau khi chuyển đổi. Cách tiếp cận này đảm bảo ngày hợp lệ và có thể sử dụng như một đối tượng Date trong mã nghiệp vụ. Đối với các ràng buộc về thời gian, hãy thêm các custom validator như kiểm tra xem ngày có ở tương lai hay không.

### #153. Làm thế nào để xử lý các quy tắc xác thực khác nhau dựa trên ngữ cảnh (tạo mới và cập nhật)?
**Mức độ:** `Junior`

Để xử lý các quy tắc xác thực khác nhau dựa trên ngữ cảnh, hãy tạo các DTO riêng biệt cho mỗi thao tác như CreateUserDto và UpdateUserDto. UpdateDto có thể dùng PartialType từ package @nestjs/mapped-types để biến tất cả các thuộc tính của CreateDto thành tùy chọn. Sự phân tách này cho phép định nghĩa các ràng buộc cụ thể cho từng trường hợp sử dụng, chẳng hạn như bắt buộc mật khẩu khi tạo nhưng tùy chọn khi cập nhật.
