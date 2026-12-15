# 01. Cơ bản về PHP

- **Công nghệ:** Laravel (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Laravel](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt chính giữa một biến và một hằng số trong PHP là gì?
- **#2** (`Junior`) — Làm thế nào để khai báo một biến đúng cách trong PHP?
- **#3** (`Junior`) — Kiểu dữ liệu được trả về bởi biểu thức sau là gì: 5 + 3.2?
- **#4** (`Junior`) — Hàm nào kiểm tra xem một biến đã được định nghĩa và không phải null?
- **#5** (`Junior`) — Làm thế nào để khai báo một hằng số của lớp trong PHP?
- **#6** (`Junior`) — Sự khác biệt giữa == và === trong PHP là gì?
- **#7** (`Junior`) — Dùng ký hiệu nào để nối chuỗi trong PHP?
- **#8** (`Junior`) — Khi nào nên dùng kiểu nullable trong PHP 8?
- **#9** (`Junior`) — Làm thế nào để tạo một mảng kết hợp trong PHP?
- **#10** (`Junior`) — Hàm nào thêm một phần tử vào cuối mảng?
- **#11** (`Junior`) — Làm thế nào để duyệt một mảng kết hợp đồng thời lấy cả khóa và giá trị?
- **#12** (`Junior`) — Sự khác biệt giữa break và continue trong một vòng lặp là gì?
- **#13** (`Junior`) — Dùng cấu trúc điều khiển nào để kiểm tra nhiều giá trị có thể của cùng một biến?
- **#14** (`Junior`) — Làm thế nào để khai báo một hàm với tham số có giá trị mặc định?
- **#15** (`Junior`) — Phạm vi của một biến được khai báo bên trong một hàm là gì?
- **#16** (`Junior`) — Làm thế nào để khai báo một hàm trả về nhiều giá trị trong PHP?
- **#17** (`Junior`) — Sự khác biệt giữa require và include trong PHP là gì?
- **#18** (`Junior`) — Làm thế nào để định nghĩa kiểu trả về cho một hàm trong PHP?
- **#19** (`Junior`) — Vai trò của từ khóa namespace trong PHP là gì?
- **#20** (`Junior`) — Làm thế nào để nhập một lớp từ một namespace khác trong PHP?
- **#21** (`Junior`) — Cấu trúc nào cho phép bắt và xử lý lỗi thời gian chạy trong PHP?
- **#22** (`Junior`) — Làm thế nào để ném một ngoại lệ tùy chỉnh trong PHP?
- **#23** (`Junior`) — Sự khác biệt giữa Exception và Error trong PHP 7+ là gì?
- **#24** (`Junior`) — Làm thế nào để bắt nhiều kiểu exception khác nhau trong một khối catch duy nhất ở PHP 7.1+?
- **#25** (`Junior`) — Đâu là cách thực hành tốt nhất để xử lý lỗi trong một ứng dụng PHP hiện đại?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt chính giữa một biến và một hằng số trong PHP là gì?
**Mức độ:** `Junior`

Một hằng số được định nghĩa một lần và giá trị của nó không thể thay đổi sau đó, khác với một biến mà giá trị có thể thay đổi bất cứ lúc nào trong quá trình thực thi script. Hằng số được khai báo bằng define() hoặc const và không cần ký hiệu $ trước tên. Chúng đặc biệt hữu ích để lưu trữ các giá trị cấu hình không bao giờ được thay đổi, như đường dẫn file, URL gốc hoặc API key.

### #2. Làm thế nào để khai báo một biến đúng cách trong PHP?
**Mức độ:** `Junior`

Trong PHP, tất cả các biến phải bắt đầu bằng ký hiệu $ theo sau là tên biến. Tên có thể chứa chữ cái, số và dấu gạch dưới, nhưng bắt buộc phải bắt đầu bằng một chữ cái hoặc dấu gạch dưới. PHP phân biệt chữ hoa chữ thường đối với tên biến, nghĩa là $name và $Name là hai biến khác nhau. Không cần khai báo kiểu khi tạo một biến vì PHP là ngôn ngữ kiểu động.

### #3. Kiểu dữ liệu được trả về bởi biểu thức sau là gì: 5 + 3.2?
**Mức độ:** `Junior`

Khi một phép toán số học liên quan đến một số nguyên và một số dấu phẩy động, PHP tự động chuyển đổi kết quả thành float để giữ độ chính xác thập phân. Việc chuyển đổi kiểu tự động này được gọi là type juggling hoặc ép kiểu. Trong ví dụ này, 5 là một integer và 3.2 là một float, vì vậy kết quả 8.2 sẽ tự động là một float. Đây là hành vi quan trọng cần hiểu để tránh lỗi tính toán trong các ứng dụng tài chính hoặc khoa học.

### #4. Hàm nào kiểm tra xem một biến đã được định nghĩa và không phải null?
**Mức độ:** `Junior`

Hàm isset() trả về true nếu biến tồn tại và có giá trị khác null. Đây là phương pháp được khuyến nghị để kiểm tra sự tồn tại của một biến trước khi sử dụng, nhằm tránh lỗi khi truy cập một biến chưa được định nghĩa. Nó khác với empty() vốn cũng kiểm tra xem giá trị có được PHP coi là rỗng hay không, và khác với is_null() vốn kiểm tra cụ thể xem giá trị có đúng là null hay không. isset() đặc biệt hữu ích khi lấy dữ liệu form hoặc phần tử mảng.

### #5. Làm thế nào để khai báo một hằng số của lớp trong PHP?
**Mức độ:** `Junior`

Từ khóa const được dùng để khai báo các hằng số của lớp, có thể truy cập thông qua tên lớp hoặc toán tử self bên trong lớp. Khác với define() vốn tạo ra hằng số toàn cục, const cho phép tạo các hằng số được đóng gói trong ngữ cảnh của một lớp. Hằng số của lớp hữu ích để định nghĩa các giá trị bất biến liên quan đến logic của lớp, như trạng thái, mã lỗi hoặc cấu hình. Chúng có thể truy cập mà không cần khởi tạo lớp.

### #6. Sự khác biệt giữa == và === trong PHP là gì?
**Mức độ:** `Junior`

Toán tử == thực hiện so sánh giá trị với chuyển đổi kiểu tự động, trong khi === thực hiện so sánh nghiêm ngặt kiểm tra cả giá trị lẫn kiểu. Ví dụ, 5 == '5' trả về true vì PHP chuyển chuỗi thành số, nhưng 5 === '5' trả về false vì kiểu khác nhau. Nên dùng === trong hầu hết các trường hợp để tránh các lỗi tinh vi liên quan đến chuyển đổi kiểu tự động. Sự phân biệt này đặc biệt quan trọng khi so sánh với các giá trị như false, null, 0 hoặc chuỗi rỗng.

### #7. Dùng ký hiệu nào để nối chuỗi trong PHP?
**Mức độ:** `Junior`

Dấu chấm là toán tử nối chuỗi tiêu chuẩn trong PHP, khác với nhiều ngôn ngữ khác sử dụng dấu cộng. Nó cho phép nối nhiều chuỗi hoặc kết hợp biến với văn bản. PHP cũng cung cấp toán tử .= để nối và gán trong một thao tác duy nhất. Một giải pháp hiện đại là sử dụng nội suy biến bên trong dấu nháy kép, thường dễ đọc hơn cho các phép nối đơn giản. Việc lựa chọn giữa các phương pháp này phụ thuộc vào ngữ cảnh và sở thích về phong cách code.

### #8. Khi nào nên dùng kiểu nullable trong PHP 8?
**Mức độ:** `Junior`

Kiểu nullable được khai báo với dấu chấm hỏi trước kiểu và cho phép một biến hoặc tham số chấp nhận hoặc một giá trị của kiểu được chỉ định hoặc null. Chúng đặc biệt hữu ích cho các tham số tùy chọn của hàm, các thuộc tính lớp có thể chưa được khởi tạo, hoặc các giá trị trả về có thể thất bại. Ví dụ, một hàm tìm kiếm có thể trả về một đối tượng User hoặc null nếu không tìm thấy người dùng. Đây là thực hành được khuyến nghị để làm cho code rõ ràng hơn và tận dụng việc kiểm tra kiểu tĩnh của PHP.

### #9. Làm thế nào để tạo một mảng kết hợp trong PHP?
**Mức độ:** `Junior`

Một mảng kết hợp sử dụng các khóa tùy chỉnh thay vì chỉ số số học, cho phép truy cập các giá trị thông qua các tên có ý nghĩa. Nó được khai báo bằng cú pháp dấu ngoặc vuông và toán tử mũi tên đôi để liên kết khóa và giá trị. Mảng kết hợp cực kỳ hữu ích để biểu diễn các cấu trúc dữ liệu phức tạp như đối tượng JSON, cấu hình, hoặc kết quả truy vấn cơ sở dữ liệu. PHP cũng cho phép trộn chỉ số số học và khóa văn bản trong cùng một mảng, mặc dù điều này không phải lúc nào cũng được khuyến nghị vì sự rõ ràng của code.

### #10. Hàm nào thêm một phần tử vào cuối mảng?
**Mức độ:** `Junior`

Hàm array_push() thêm một hoặc nhiều phần tử vào cuối mảng và trả về tổng số phần tử mới. Một giải pháp ngắn gọn hơn là sử dụng cú pháp dấu ngoặc vuông rỗng, tạo ra kết quả tương tự cho một phần tử đơn lẻ. array_push() đặc biệt hữu ích khi cần thêm nhiều phần tử trong một thao tác. Nó sửa đổi trực tiếp mảng gốc thay vì tạo một bản sao. Để thêm một phần tử vào đầu mảng, hàm tương ứng là array_unshift().

### #11. Làm thế nào để duyệt một mảng kết hợp đồng thời lấy cả khóa và giá trị?
**Mức độ:** `Junior`

Vòng lặp foreach với cú pháp khóa-giá trị là phương pháp tự nhiên và dễ đọc nhất để duyệt một mảng kết hợp trong PHP. Nó cho phép truy cập đồng thời cả khóa và giá trị của mỗi phần tử mà không cần dùng chỉ số hoặc hàm bổ sung. Cách tiếp cận này hoạt động tốt với cả mảng có chỉ số và mảng kết hợp, khiến nó trở thành công cụ ưu tiên cho việc lặp. Nó hiệu quả và an toàn hơn việc dùng vòng lặp while với each(), vốn đã bị loại bỏ kể từ PHP 7.2.

### #12. Sự khác biệt giữa break và continue trong một vòng lặp là gì?
**Mức độ:** `Junior`

Câu lệnh break ngay lập tức kết thúc vòng lặp và tiếp tục thực thi sau nó, trong khi continue chuyển trực tiếp sang lần lặp tiếp theo mà không thực thi phần code còn lại của lần lặp hiện tại. break hữu ích để thoát khỏi vòng lặp ngay khi một điều kiện được thỏa mãn, ví dụ khi tìm kiếm một phần tử cụ thể. continue cho phép bỏ qua một số lần lặp trong khi vẫn tiếp tục vòng lặp, như bỏ qua các giá trị null trong xử lý. Cả hai câu lệnh đều chấp nhận một tham số số học tùy chọn để xử lý các vòng lặp lồng nhau.

### #13. Dùng cấu trúc điều khiển nào để kiểm tra nhiều giá trị có thể của cùng một biến?
**Mức độ:** `Junior`

Câu lệnh switch được thiết kế đặc biệt để so sánh một biến với nhiều giá trị có thể một cách rõ ràng và hiệu quả. Nó dễ đọc hơn một chuỗi if-elseif khi cần kiểm tra nhiều trường hợp. Mỗi case phải kết thúc bằng break để ngăn việc thực thi liên tiếp (fall-through) các case tiếp theo, trừ khi hành vi này là cố ý. Case default là tùy chọn nhưng được khuyến nghị để xử lý các giá trị không lường trước. PHP 8 giới thiệu biểu thức match, cung cấp một giải pháp hiện đại và nghiêm ngặt hơn so với switch truyền thống.

### #14. Làm thế nào để khai báo một hàm với tham số có giá trị mặc định?
**Mức độ:** `Junior`

Trong PHP, các tham số mặc định được khai báo bằng cách gán một giá trị trực tiếp trong chữ ký của hàm. Các tham số có giá trị mặc định phải được đặt sau các tham số bắt buộc. Khi hàm được gọi mà không cung cấp tham số này, giá trị mặc định sẽ được sử dụng tự động. Tính năng này cho phép tạo các hàm linh hoạt mà không cần định nghĩa nhiều phiên bản với số lượng tham số khác nhau. Giá trị mặc định có thể là hằng số, giá trị literal, hoặc kể từ PHP 8.1, các biểu thức đơn giản.

### #15. Phạm vi của một biến được khai báo bên trong một hàm là gì?
**Mức độ:** `Junior`

Các biến được khai báo bên trong một hàm có phạm vi cục bộ, nghĩa là chúng chỉ tồn tại trong quá trình thực thi hàm và không thể truy cập từ bên ngoài. Đây là một nguyên tắc cơ bản của tính đóng gói, giúp tránh xung đột tên và các tác dụng phụ không mong muốn. Để truy cập các biến được định nghĩa bên ngoài hàm, phải truyền chúng dưới dạng tham số hoặc dùng từ khóa global, mặc dù cách tiếp cận sau thường không được khuyến khích vì nó tạo ra các phụ thuộc ngầm và làm cho code khó kiểm thử hơn.

### #16. Làm thế nào để khai báo một hàm trả về nhiều giá trị trong PHP?
**Mức độ:** `Junior`

PHP không cho phép trả về nhiều giá trị một cách tự nhiên, nhưng có thể trả về một mảng chứa tất cả các giá trị cần thiết. Bên gọi sau đó có thể dùng giải cấu trúc mảng (destructuring) để trích xuất các giá trị vào các biến riêng biệt. Kể từ PHP 7.1, cú pháp giải cấu trúc ngắn với dấu ngoặc vuông làm cho thao tác này dễ đọc hơn. Một giải pháp thay thế là trả về một đối tượng hoặc một mảng kết hợp với các khóa được đặt tên để rõ ràng hơn. Cách tiếp cận này được ưu tiên hơn so với biến toàn cục hoặc tham số truyền theo tham chiếu.

### #17. Sự khác biệt giữa require và include trong PHP là gì?
**Mức độ:** `Junior`

Sự khác biệt chính nằm ở hành vi khi việc tải file thất bại. require tạo ra một lỗi nghiêm trọng làm dừng việc thực thi script nếu không tìm thấy file hoặc không thể truy cập, trong khi include chỉ phát ra một cảnh báo và cho phép script tiếp tục. require nên được dùng cho các file thiết yếu đối với hoạt động của ứng dụng, như các file cấu hình hoặc các lớp quan trọng. include phù hợp hơn cho các file tùy chọn như template hoặc widget. Các biến thể require_once và include_once ngăn việc nạp nhiều lần cùng một file.

### #18. Làm thế nào để định nghĩa kiểu trả về cho một hàm trong PHP?
**Mức độ:** `Junior`

Kể từ PHP 7.0, kiểu trả về được khai báo bằng cách thêm dấu hai chấm theo sau là kiểu sau danh sách tham số và trước dấu ngoặc nhọn mở. Thực hành này cải thiện độ an toàn của code bằng cách đảm bảo hàm luôn trả về kiểu mong đợi, và tạo điều kiện thuận lợi cho việc phát hiện lỗi khi chạy. PHP 7.1 đã thêm hỗ trợ kiểu void cho các hàm không có giá trị trả về, và PHP 8.0 giới thiệu union types cho phép chỉ định nhiều kiểu có thể. Kiểu nghiêm ngặt có thể được bật bằng declare(strict_types=1) để kiểm tra chặt chẽ hơn nữa.

### #19. Vai trò của từ khóa namespace trong PHP là gì?
**Mức độ:** `Junior`

Namespaces cho phép tổ chức code bằng cách nhóm các lớp, hàm và hằng số liên quan vào các không gian tên logic, từ đó tránh xung đột tên giữa các thư viện hoặc các phần khác nhau của một ứng dụng. Chúng đặc biệt quan trọng trong các dự án quy mô lớn hoặc khi sử dụng các gói bên thứ ba qua Composer. Khai báo namespace phải là câu lệnh đầu tiên trong file PHP, trước bất kỳ code nào khác. Namespaces hỗ trợ phân cấp với các namespace con được ngăn cách bằng dấu gạch chéo ngược, giúp tổ chức code theo mô-đun và tự động nạp (autoloading) theo PSR-4.

### #20. Làm thế nào để nhập một lớp từ một namespace khác trong PHP?
**Mức độ:** `Junior`

Từ khóa use đặt ở đầu file cho phép nhập các lớp, interface hoặc trait từ các namespace khác, làm cho việc sử dụng chúng ngắn gọn hơn mà không cần chỉ định đường dẫn đầy đủ mỗi lần. Có thể nhập nhiều phần tử từ cùng một namespace trong một khai báo use duy nhất với dấu ngoặc nhọn. Việc đặt bí danh bằng từ khóa as cho phép giải quyết xung đột tên hoặc rút ngắn các tên lớp quá dài. Các câu lệnh use chỉ ảnh hưởng đến file hiện tại và phải được đặt sau khai báo namespace nhưng trước bất kỳ câu lệnh code nào khác.

### #21. Cấu trúc nào cho phép bắt và xử lý lỗi thời gian chạy trong PHP?
**Mức độ:** `Junior`

Khối try-catch là cơ chế xử lý ngoại lệ tiêu chuẩn trong PHP. Code có thể tạo ra lỗi được đặt trong khối try, và các ngoại lệ được ném ra sẽ bị chặn và xử lý trong một hoặc nhiều khối catch tương ứng với các kiểu ngoại lệ dự kiến. PHP 7 giới thiệu phân cấp Throwable cho phép bắt cả ngoại lệ lẫn lỗi. Có thể thêm một khối finally luôn được thực thi, dù ngoại lệ có được ném ra hay không, hữu ích cho việc dọn dẹp tài nguyên. Các ngoại lệ không được bắt sẽ gây ra lỗi nghiêm trọng.

### #22. Làm thế nào để ném một ngoại lệ tùy chỉnh trong PHP?
**Mức độ:** `Junior`

Từ khóa throw theo sau là một thể hiện ngoại lệ cho phép ném một ngoại lệ làm gián đoạn luồng thực thi bình thường. Để tạo một ngoại lệ tùy chỉnh, phải định nghĩa một lớp kế thừa Exception hoặc một trong các lớp con của nó. Các ngoại lệ tùy chỉnh cho phép tạo một phân cấp lỗi riêng cho ứng dụng, giúp quản lý chi tiết các loại lỗi khác nhau. Nên truyền một thông điệp mô tả và tùy chọn một mã lỗi cho constructor của ngoại lệ. Ngoại lệ nên được dùng cho các tình huống ngoại lệ, không phải cho việc kiểm soát luồng bình thường.

### #23. Sự khác biệt giữa Exception và Error trong PHP 7+ là gì?
**Mức độ:** `Junior`

Kể từ PHP 7, Exception đại diện cho các lỗi ứng dụng được ném ra một cách rõ ràng bởi code, trong khi Error đại diện cho các lỗi nội bộ của PHP như lỗi kiểu, gọi hàm không tồn tại, hoặc các vấn đề về bộ nhớ. Cả hai đều triển khai interface Throwable, cho phép bắt chúng trong một khối catch. Sự tách biệt này cho phép phân biệt các vấn đề logic nghiệp vụ với các vấn đề lập trình. Thường nên để các Error lan truyền vì chúng thường chỉ ra các bug nghiêm trọng cần sửa code thay vì xử lý khi chạy.

### #24. Làm thế nào để bắt nhiều kiểu exception khác nhau trong một khối catch duy nhất ở PHP 7.1+?
**Mức độ:** `Junior`

PHP 7.1 giới thiệu cú pháp multi-catch cho phép chỉ định nhiều kiểu exception được phân tách bằng ký hiệu pipe trong một khối catch duy nhất. Tính năng này tránh trùng lặp mã khi nhiều kiểu exception phải được xử lý giống hệt nhau. Các kiểu exception được đánh giá từ trái sang phải, và kiểu khớp đầu tiên được sử dụng. Cách tiếp cận này ngắn gọn và dễ bảo trì hơn so với việc định nghĩa nhiều khối catch với mã giống hệt nhau, hoặc sử dụng một catch duy nhất cho interface Throwable vốn quá chung chung.

### #25. Đâu là cách thực hành tốt nhất để xử lý lỗi trong một ứng dụng PHP hiện đại?
**Mức độ:** `Junior`

Cách thực hành tốt nhất là sử dụng exception cho các lỗi có thể dự đoán và cấu hình một exception handler toàn cục để ghi log và trình bày sạch sẽ các lỗi không được bắt. Nên bật chế độ nghiêm ngặt với declare(strict_types=1) để phát hiện sớm các lỗi kiểu, sử dụng kiểu trả về và kiểu tham số rõ ràng, và tạo một hệ thống phân cấp exception tùy chỉnh cho ứng dụng. Trong môi trường production, error_reporting nên là E_ALL nhưng display_errors bị tắt, cùng với một hệ thống logging mạnh mẽ. Các exception nên được ghi tài liệu trong PHPDoc và được bắt ở cấp độ phù hợp của ứng dụng.
