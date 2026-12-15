# 01. Kiến thức nền tảng JavaScript

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt chính giữa var và let trong JavaScript là gì?
- **#2** (`Junior`) — Khi nào nên dùng const thay vì let để khai báo một biến?
- **#3** (`Junior`) — Các kiểu primitive trong JavaScript là gì?
- **#4** (`Junior`) — Sự khác biệt giữa null và undefined trong JavaScript là gì?
- **#5** (`Junior`) — Nên dùng toán tử nào để so sánh nghiêm ngặt hai giá trị trong JavaScript?
- **#6** (`Junior`) — Làm thế nào để kiểm tra kiểu của một biến trong JavaScript?
- **#7** (`Junior`) — Giá trị của typeof đối với một mảng trong JavaScript là gì?
- **#8** (`Junior`) — Làm thế nào để khai báo một hàm cổ điển trong JavaScript?
- **#9** (`Junior`) — Cú pháp của một arrow function trong JavaScript là gì?
- **#10** (`Junior`) — Sự khác biệt chính giữa arrow function và hàm cổ điển liên quan đến this là gì?
- **#11** (`Junior`) — Làm thế nào để tạo một chuỗi với các biến được nội suy trong JavaScript?
- **#12** (`Junior`) — Spread operator (...) được dùng để làm gì với một mảng?
- **#13** (`Junior`) — Làm thế nào để sử dụng rest parameter trong một hàm?
- **#14** (`Junior`) — Làm thế nào để định nghĩa giá trị mặc định cho một tham số của hàm?
- **#15** (`Junior`) — Làm thế nào để trích xuất các thuộc tính từ một đối tượng bằng destructuring?
- **#16** (`Junior`) — Làm thế nào để trích xuất các phần tử từ một array bằng destructuring?
- **#17** (`Junior`) — Ternary operator hoạt động như thế nào trong JavaScript?
- **#18** (`Junior`) — Những giá trị nào được coi là falsy trong JavaScript?
- **#19** (`Junior`) — Sự khác biệt giữa block scope và function scope là gì?
- **#20** (`Junior`) — Làm thế nào để kết hợp spread operator với destructuring để trích xuất phần rest của một object?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt chính giữa var và let trong JavaScript là gì?
**Mức độ:** `Junior`

Sự khác biệt cơ bản nằm ở scope của biến. let có block scope, nghĩa là một biến khai báo bằng let chỉ tồn tại bên trong khối nơi nó được định nghĩa (giữa các dấu ngoặc nhọn). var có function scope, điều này có thể gây ra những hành vi không mong muốn vì biến có thể truy cập được bên ngoài khối. Sự khác biệt về scope này khiến let trở thành lựa chọn được khuyến nghị để tránh các lỗi liên quan đến hoisting và scope.

### #2. Khi nào nên dùng const thay vì let để khai báo một biến?
**Mức độ:** `Junior`

const nên được dùng khi một biến sẽ không bao giờ được gán lại sau khi khai báo ban đầu. Một thông lệ tốt là khai báo tất cả các biến bằng const theo mặc định, rồi chỉ chuyển sang let khi cần gán lại. Điều này làm cho mã dễ dự đoán hơn và giúp hiểu ý định của lập trình viên. Lưu ý: const ngăn việc gán lại nhưng không ngăn việc sửa đổi các thuộc tính của một object.

### #3. Các kiểu primitive trong JavaScript là gì?
**Mức độ:** `Junior`

JavaScript có bảy kiểu primitive: string cho chuỗi ký tự, number cho số nguyên và số thập phân, boolean cho các giá trị true và false, undefined cho các biến chưa khởi tạo, null để biểu thị sự vắng mặt giá trị một cách có chủ đích, symbol để tạo các định danh duy nhất, và bigint cho các số nguyên lớn. Các kiểu primitive là bất biến và được so sánh theo giá trị, khác với object được so sánh theo tham chiếu.

### #4. Sự khác biệt giữa null và undefined trong JavaScript là gì?
**Mức độ:** `Junior`

undefined là giá trị mặc định của một biến đã được khai báo nhưng chưa được gán; nó được engine JavaScript gán tự động. null là một giá trị được lập trình viên gán một cách rõ ràng để biểu thị sự vắng mặt giá trị có chủ đích. Sự phân biệt này rất quan trọng: undefined thường có nghĩa là một thứ gì đó chưa được khởi tạo, trong khi null biểu thị một quyết định có chủ đích để thể hiện sự trống rỗng.

### #5. Nên dùng toán tử nào để so sánh nghiêm ngặt hai giá trị trong JavaScript?
**Mức độ:** `Junior`

Toán tử so sánh nghiêm ngặt === so sánh cả giá trị lẫn kiểu của các toán hạng mà không thực hiện chuyển đổi kiểu. Đây là phương pháp được khuyến nghị cho việc so sánh vì nó tránh được những hành vi bất ngờ liên quan đến type coercion. Toán tử == thực hiện chuyển đổi kiểu trước khi so sánh, điều này có thể tạo ra kết quả không mong muốn như 0 == false trả về true.

### #6. Làm thế nào để kiểm tra kiểu của một biến trong JavaScript?
**Mức độ:** `Junior`

Toán tử typeof xác định kiểu của một giá trị bằng cách trả về một chuỗi chỉ ra kiểu đó. Nó hữu ích cho việc kiểm tra kiểu cơ bản. Tuy nhiên, typeof có một vài điểm đặc biệt: nó trả về 'object' cho null (lỗi lịch sử) và cho mảng. Để kiểm tra xem một giá trị có phải là mảng hay không, tốt hơn nên dùng Array.isArray(), và với null thì dùng phép so sánh trực tiếp.

### #7. Giá trị của typeof đối với một mảng trong JavaScript là gì?
**Mức độ:** `Junior`

Trong JavaScript, typeof trả về 'object' đối với một mảng vì về mặt kỹ thuật mảng là đối tượng. Đây là một điểm đặc biệt quan trọng cần biết vì nó có thể gây nhầm lẫn. Để kiểm tra cụ thể xem một giá trị có phải là mảng hay không, hãy dùng Array.isArray() trả về một giá trị boolean. Phương thức này đáng tin cậy và hoạt động ngay cả với các mảng từ những ngữ cảnh thực thi khác như iframe.

### #8. Làm thế nào để khai báo một hàm cổ điển trong JavaScript?
**Mức độ:** `Junior`

Một hàm cổ điển được khai báo bằng từ khóa function theo sau là tên hàm, dấu ngoặc đơn chứa các tham số, và một khối mã nằm giữa dấu ngoặc nhọn. Các hàm khai báo theo cách này được hoisting, nghĩa là chúng có thể được gọi trước khi khai báo trong mã. Hành vi này hữu ích nhưng có thể khiến mã kém dự đoán hơn nếu dùng sai cách.

### #9. Cú pháp của một arrow function trong JavaScript là gì?
**Mức độ:** `Junior`

Một arrow function dùng cú pháp với mũi tên => giữa các tham số và thân hàm. Với một tham số duy nhất, dấu ngoặc đơn là tùy chọn. Nếu thân hàm chỉ chứa một biểu thức, dấu ngoặc nhọn và return là tùy chọn vì giá trị được trả về một cách ngầm định. Cú pháp ngắn gọn này đặc biệt phù hợp cho callbacks và các hàm ngắn dùng với các phương thức của mảng.

### #10. Sự khác biệt chính giữa arrow function và hàm cổ điển liên quan đến this là gì?
**Mức độ:** `Junior`

arrow functions không có ngữ cảnh this riêng, chúng thừa kế this từ phạm vi bao quanh tại thời điểm định nghĩa. Điều này được gọi là lexical binding. Các hàm cổ điển có this riêng phụ thuộc vào cách chúng được gọi. Sự khác biệt này khiến arrow functions lý tưởng cho callbacks khi bạn muốn giữ lại ngữ cảnh this của mã xung quanh, nhưng không phù hợp khi làm phương thức của đối tượng.

### #11. Làm thế nào để tạo một chuỗi với các biến được nội suy trong JavaScript?
**Mức độ:** `Junior`

Template literals sử dụng backtick và cho phép chèn các biểu thức JavaScript thông qua cú pháp ${expression}. Chúng mang lại nhiều lợi ích: nội suy biến mà không cần nối chuỗi, hỗ trợ chuỗi nhiều dòng một cách tự nhiên và khả năng bao gồm bất kỳ biểu thức JavaScript nào. Cú pháp này giúp mã dễ đọc và dễ bảo trì hơn so với cách nối chuỗi truyền thống bằng toán tử +.

### #12. Spread operator (...) được dùng để làm gì với một mảng?
**Mức độ:** `Junior`

Spread operator cho phép trải một mảng thành các phần tử riêng lẻ của nó. Nó thường được dùng để shallow copy mảng, kết hợp nhiều mảng hoặc truyền các phần tử của mảng dưới dạng các đối số riêng biệt cho một hàm. Đây là một lựa chọn dễ đọc hơn so với các phương thức như concat() hoặc apply(). Lưu ý: bản sao là shallow copy, các đối tượng lồng nhau vẫn được truyền theo tham chiếu.

### #13. Làm thế nào để sử dụng rest parameter trong một hàm?
**Mức độ:** `Junior`

Rest parameter sử dụng cú pháp giống như spread (...) nhưng trong một ngữ cảnh khác: nó gom nhiều đối số vào một mảng duy nhất. Nó phải là tham số cuối cùng của hàm. Điều này hữu ích để tạo các hàm chấp nhận số lượng đối số thay đổi. Khác với đối tượng arguments của các hàm cổ điển, rest parameter tạo ra một mảng thực sự với tất cả các phương thức của nó.

### #14. Làm thế nào để định nghĩa giá trị mặc định cho một tham số của hàm?
**Mức độ:** `Junior`

Các tham số mặc định được định nghĩa trực tiếp trong chữ ký hàm với cú pháp parameter = value. Nếu đối số không được cung cấp hoặc là undefined khi gọi, giá trị mặc định sẽ được sử dụng. Giá trị mặc định có thể là các biểu thức, bao gồm cả lời gọi hàm hoặc tham chiếu đến các tham số khác. Tính năng ES6 này giúp mã ngắn gọn hơn bằng cách tránh các kiểm tra thủ công trong thân hàm.

### #15. Làm thế nào để trích xuất các thuộc tính từ một đối tượng bằng destructuring?
**Mức độ:** `Junior`

Destructuring đối tượng sử dụng dấu ngoặc nhọn để trích xuất các thuộc tính theo tên và gán chúng cho các biến. Cú pháp const { prop1, prop2 } = object tạo ra các biến có cùng tên với các thuộc tính. Có thể đổi tên các biến bằng cú pháp { oldName: newName } hoặc định nghĩa giá trị mặc định. Kỹ thuật này đơn giản hóa việc truy cập thuộc tính và giúp mã dễ đọc hơn.

### #16. Làm thế nào để trích xuất các phần tử từ một array bằng destructuring?
**Mức độ:** `Junior`

Destructuring của array sử dụng brackets để trích xuất các phần tử theo vị trí của chúng. Cú pháp const [first, second] = array gán các phần tử theo thứ tự. Bạn có thể bỏ qua các phần tử bằng dấu phẩy, dùng rest operator để thu thập các phần tử còn lại, hoặc định nghĩa giá trị mặc định. Kỹ thuật này đặc biệt hữu ích để hoán đổi giá trị hoặc lấy nhiều giá trị trả về từ một hàm.

### #17. Ternary operator hoạt động như thế nào trong JavaScript?
**Mức độ:** `Junior`

Ternary operator là một biểu thức điều kiện gọn gàng với cú pháp condition ? valueIfTrue : valueIfFalse. Nó đánh giá điều kiện và trả về giá trị đầu tiên nếu đúng, ngược lại trả về giá trị thứ hai. Nó hữu ích cho các phép gán điều kiện đơn giản hoặc trả về giá trị. Đối với các điều kiện phức tạp với nhiều nhánh, nên dùng if/else để giữ cho mã dễ đọc.

### #18. Những giá trị nào được coi là falsy trong JavaScript?
**Mức độ:** `Junior`

Trong JavaScript, các giá trị falsy là những giá trị được đánh giá là false trong ngữ cảnh boolean: false, 0, -0, empty string, null, undefined và NaN. Tất cả các giá trị khác đều là truthy, bao gồm empty arrays, empty objects và chuỗi 'false'. Hiểu các giá trị falsy là điều cốt yếu để viết các điều kiện đúng và tránh các lỗi tinh vi khi kiểm tra điều kiện.

### #19. Sự khác biệt giữa block scope và function scope là gì?
**Mức độ:** `Junior`

Block scope giới hạn khả năng nhìn thấy của một biến trong khối mã nằm giữa các curly braces nơi nó được khai báo (if, for, while, v.v.). Function scope giới hạn khả năng nhìn thấy trong toàn bộ hàm bao quanh. let và const có block scope, trong khi var có function scope. Block scope hạn chế hơn và dễ dự đoán hơn, giúp tránh xung đột tên và các tác dụng phụ không mong muốn trong mã.

### #20. Làm thế nào để kết hợp spread operator với destructuring để trích xuất phần rest của một object?
**Mức độ:** `Junior`

Cú pháp rest trong destructuring cho phép trích xuất một số thuộc tính được đặt tên và gom tất cả các thuộc tính còn lại vào một object mới. Với const { prop1, ...rest } = object, prop1 nhận giá trị của nó và rest trở thành một object chứa tất cả các thuộc tính khác. Kỹ thuật này rất hữu ích để tách một số thuộc tính khỏi một object hoặc tạo các bản sao một phần mà không có một số khóa nhất định.
