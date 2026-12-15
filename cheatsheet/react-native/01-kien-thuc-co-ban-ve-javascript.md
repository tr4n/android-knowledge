# 01. Kiến thức cơ bản về JavaScript

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt chính giữa let và var trong JavaScript là gì?
- **#2** (`Junior`) — Điều gì xảy ra khi truy cập một biến let trước khi khai báo?
- **#3** (`Junior`) — Đặc điểm chính của const trong JavaScript là gì?
- **#4** (`Junior`) — Các kiểu nguyên thủy trong JavaScript là gì?
- **#5** (`Junior`) — Kết quả của typeof null trong JavaScript là gì?
- **#6** (`Junior`) — Closure trong JavaScript là gì?
- **#7** (`Junior`) — Trường hợp sử dụng chính của closure trong JavaScript là gì?
- **#8** (`Junior`) — Giá trị của this trong arrow function là gì?
- **#9** (`Junior`) — Sự khác biệt giữa == và === trong JavaScript là gì?
- **#10** (`Junior`) — Destructuring đối tượng trong JavaScript hoạt động như thế nào?
- **#11** (`Junior`) — Làm thế nào để đổi tên một biến trong khi destructuring đối tượng?
- **#12** (`Junior`) — Sự khác biệt giữa spread operator và rest operator là gì?
- **#13** (`Junior`) — Làm thế nào để sử dụng spread operator để sao chép một đối tượng?
- **#14** (`Junior`) — Giá trị của this trong một hàm truyền thống được gọi mà không có ngữ cảnh là gì?
- **#15** (`Junior`) — Làm thế nào để đặt giá trị mặc định trong khi destructuring?
- **#16** (`Junior`) — Sự khác biệt giữa null và undefined trong JavaScript là gì?
- **#17** (`Junior`) — Toán tử nullish coalescing (??) làm gì trong JavaScript?
- **#18** (`Junior`) — Destructuring mảng trong JavaScript hoạt động như thế nào?
- **#19** (`Junior`) — Sử dụng phương thức nào để thay đổi ngữ cảnh this của một hàm?
- **#20** (`Junior`) — Lợi thế chính của arrow function so với các hàm truyền thống là gì?
- **#21** (`Junior`) — Làm thế nào để kết hợp đổi tên và giá trị mặc định khi destructuring object?
- **#22** (`Junior`) — Toán tử optional chaining (?.) làm gì trong JavaScript?
- **#23** (`Junior`) — Làm thế nào để tạo một object với computed properties (thuộc tính được tính toán)?
- **#24** (`Junior`) — Cú pháp shorthand để định nghĩa một phương thức trong object literal là gì?
- **#25** (`Junior`) — Cú pháp shorthand thuộc tính { variable } làm gì trong object literal?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt chính giữa let và var trong JavaScript là gì?
**Mức độ:** `Junior`

let có phạm vi khối (block scope) trong khi var có phạm vi hàm (function scope). Điều này có nghĩa là một biến được khai báo bằng let chỉ có thể truy cập trong khối nơi nó được định nghĩa (giữa các dấu ngoặc nhọn), trong khi var có thể truy cập trong toàn bộ hàm. Sự khác biệt này rất quan trọng để tránh các lỗi liên quan đến hoisting và các biến bị rò rỉ ra ngoài ngữ cảnh dự định của chúng.

### #2. Điều gì xảy ra khi truy cập một biến let trước khi khai báo?
**Mức độ:** `Junior`

Một ReferenceError được ném ra vì biến đang ở trong Temporal Dead Zone (TDZ). Không giống như var được hoisting với giá trị undefined, các biến let được hoisting nhưng vẫn không thể truy cập cho đến khi được khai báo. Vùng chết tạm thời này giúp phát hiện các lỗi lập trình khi một biến được sử dụng trước khi được định nghĩa.

### #3. Đặc điểm chính của const trong JavaScript là gì?
**Mức độ:** `Junior`

const ngăn việc gán lại tham chiếu nhưng không ngăn việc thay đổi nội dung. Đối với các kiểu nguyên thủy, điều này có nghĩa là giá trị không thể thay đổi. Đối với đối tượng và mảng, tham chiếu vẫn giữ nguyên nhưng các thuộc tính hoặc phần tử có thể được sửa đổi. Sử dụng const theo mặc định là một thực hành tốt vì nó thể hiện ý định không gán lại biến.

### #4. Các kiểu nguyên thủy trong JavaScript là gì?
**Mức độ:** `Junior`

Bảy kiểu nguyên thủy là: string, number, boolean, null, undefined, symbol và bigint. Các kiểu nguyên thủy là bất biến và được truyền theo giá trị. Không giống như đối tượng được truyền theo tham chiếu, việc sửa đổi một bản sao của kiểu nguyên thủy không làm thay đổi bản gốc. Symbol tạo ra các định danh duy nhất và bigint xử lý các số nguyên vượt quá Number.MAX_SAFE_INTEGER.

### #5. Kết quả của typeof null trong JavaScript là gì?
**Mức độ:** `Junior`

typeof null trả về 'object', đây là một lỗi mang tính lịch sử của JavaScript vẫn tồn tại vì lý do tương thích. Trong lần triển khai JavaScript đầu tiên, các giá trị được biểu diễn bằng một thẻ kiểu và null sử dụng thẻ 0 tương ứng với đối tượng. Để kiểm tra xem một giá trị có phải là null hay không, tốt hơn nên sử dụng phép so sánh nghiêm ngặt với === null.

### #6. Closure trong JavaScript là gì?
**Mức độ:** `Junior`

Closure là một hàm giữ quyền truy cập vào các biến từ phạm vi cha của nó ngay cả sau khi phạm vi đó đã thực thi xong. Cơ chế này cho phép tạo dữ liệu riêng tư, factory function và duy trì trạng thái giữa các lần gọi. Closure là nền tảng trong JavaScript và được sử dụng trong callback, event handler và React hooks như useState.

### #7. Trường hợp sử dụng chính của closure trong JavaScript là gì?
**Mức độ:** `Junior`

Closure cho phép tạo dữ liệu riêng tư và đóng gói trạng thái. Trong JavaScript không có các bộ điều chỉnh truy cập như private/public của các ngôn ngữ khác. Closure mô phỏng việc đóng gói này bằng cách giữ các biến trong phạm vi của hàm bên ngoài, không thể truy cập từ bên ngoài. Mẫu này là nền tảng của các module và React hooks.

### #8. Giá trị của this trong arrow function là gì?
**Mức độ:** `Junior`

Arrow function không có this riêng, chúng kế thừa this từ vựng (lexical this) của phạm vi bao quanh. Không giống như các hàm truyền thống nơi this phụ thuộc vào cách hàm được gọi, arrow function bắt this tại thời điểm định nghĩa. Điều này đặc biệt hữu ích trong các callback và event handler của React Native nơi this của component phải được giữ nguyên.

### #9. Sự khác biệt giữa == và === trong JavaScript là gì?
**Mức độ:** `Junior`

=== so sánh cả giá trị VÀ kiểu mà không có coercion (so sánh nghiêm ngặt), trong khi == chuyển đổi kiểu trước khi so sánh (so sánh trừu tượng). Ví dụ, '5' == 5 trả về true vì chuỗi được chuyển thành số, nhưng '5' === 5 trả về false. Sử dụng === theo mặc định là một thực hành tốt để tránh các lỗi tinh vi liên quan đến việc chuyển đổi kiểu ngầm định.

### #10. Destructuring đối tượng trong JavaScript hoạt động như thế nào?
**Mức độ:** `Junior`

Destructuring đối tượng trích xuất các thuộc tính từ một đối tượng vào các biến riêng biệt bằng cách sử dụng tên thuộc tính. Cú pháp sử dụng dấu ngoặc nhọn và cho phép đổi tên biến, đặt giá trị mặc định và trích xuất các thuộc tính lồng nhau. Nó được sử dụng nhiều trong React Native để trích xuất props và state trong các component hàm.

### #11. Làm thế nào để đổi tên một biến trong khi destructuring đối tượng?
**Mức độ:** `Junior`

Để đổi tên trong khi destructuring, sử dụng cú pháp thuộc tính: tênMới. Ví dụ, { name: userName } trích xuất thuộc tính name và lưu nó trong một biến gọi là userName. Kỹ thuật này hữu ích khi tên thuộc tính xung đột với một biến hiện có hoặc khi cần một tên mô tả hơn trong ngữ cảnh cục bộ.

### #12. Sự khác biệt giữa spread operator và rest operator là gì?
**Mức độ:** `Junior`

Spread (...) mở rộng một iterable thành các phần tử riêng lẻ (mở rộng), trong khi rest (...) thu thập nhiều phần tử thành một mảng hoặc đối tượng duy nhất (tổng hợp). Ngữ cảnh quyết định hành vi: trong lời gọi hàm hoặc tạo đối tượng/mảng, đó là spread; trong tham số hàm hoặc destructuring, đó là rest. Cả hai đều dùng cùng cú pháp ... nhưng có hiệu ứng ngược nhau.

### #13. Làm thế nào để sử dụng spread operator để sao chép một đối tượng?
**Mức độ:** `Junior`

Cú pháp { ...object } tạo một bản sao nông (shallow copy) của đối tượng. Các thuộc tính cấp đầu tiên được sao chép theo giá trị đối với kiểu nguyên thủy và theo tham chiếu đối với các đối tượng lồng nhau. Đối với việc cập nhật state trong React Native, kỹ thuật này rất cần thiết để tạo các đối tượng mới mà không làm thay đổi state hiện có, cho phép React phát hiện các thay đổi.

### #14. Giá trị của this trong một hàm truyền thống được gọi mà không có ngữ cảnh là gì?
**Mức độ:** `Junior`

Trong strict mode, this bằng undefined trong một hàm được gọi mà không có ngữ cảnh. Trong non-strict mode, this tham chiếu đến đối tượng global (window trong trình duyệt, global trong Node.js). Strict mode được bật theo mặc định trong các module ES6 và React Native. Đây là lý do tại sao arrow function được ưu tiên trong các callback của React để tránh hành vi không thể đoán trước này của this.

### #15. Làm thế nào để đặt giá trị mặc định trong khi destructuring?
**Mức độ:** `Junior`

Sử dụng cú pháp { thuộc tính = giáTrịMặcĐịnh } với dấu bằng. Giá trị mặc định chỉ được dùng nếu thuộc tính là undefined (không phải nếu là null). Kỹ thuật này rất hữu ích trong React Native để định nghĩa props mặc định trong các component hàm, tránh các lỗi liên quan đến thuộc tính bị thiếu.

### #16. Sự khác biệt giữa null và undefined trong JavaScript là gì?
**Mức độ:** `Junior`

undefined có nghĩa là một biến chưa được gán hoặc một thuộc tính không tồn tại, đó là sự vắng mặt giá trị mặc định. null là một phép gán có chủ đích biểu thị sự vắng mặt giá trị có chủ đích. Trong thực tế, dùng null để chỉ rõ rằng một biến không có giá trị và để undefined cho các trường hợp giá trị chưa bao giờ được định nghĩa.

### #17. Toán tử nullish coalescing (??) làm gì trong JavaScript?
**Mức độ:** `Junior`

Toán tử ?? trả về toán hạng bên phải chỉ khi toán hạng bên trái là null hoặc undefined. Không giống như || trả về bên phải cho bất kỳ giá trị falsy nào (0, '', false), ?? chỉ xét null và undefined. Điều này hữu ích để đặt giá trị mặc định trong khi vẫn giữ các giá trị falsy hợp lệ như 0 hoặc chuỗi rỗng.

### #18. Destructuring mảng trong JavaScript hoạt động như thế nào?
**Mức độ:** `Junior`

Destructuring mảng trích xuất các phần tử theo vị trí bằng cách sử dụng dấu ngoặc vuông. Cú pháp [a, b] = array gán phần tử đầu tiên cho a và phần tử thứ hai cho b. Có thể bỏ qua các phần tử bằng dấu phẩy [, , thứ ba], có thể sử dụng giá trị mặc định và kết hợp với rest operator [...rest] để bắt các phần tử còn lại. Đây là nền tảng của hook useState trong React.

### #19. Sử dụng phương thức nào để thay đổi ngữ cảnh this của một hàm?
**Mức độ:** `Junior`

Các phương thức call(), apply() và bind() cho phép sửa đổi ngữ cảnh this. call() và apply() thực thi hàm ngay lập tức với this mới (call với các đối số riêng lẻ, apply với một mảng). bind() trả về một hàm mới với this cố định, mà không thực thi nó. Các phương thức này ít được dùng với arrow function vì chúng tự động kế thừa this từ vựng.

### #20. Lợi thế chính của arrow function so với các hàm truyền thống là gì?
**Mức độ:** `Junior`

Arrow function tự động kế thừa this từ vựng của phạm vi bao quanh, tránh các vấn đề mất ngữ cảnh this trong callback. Với các hàm truyền thống, this trong một callback không tham chiếu đến đối tượng mong đợi nếu không có bind() rõ ràng. Arrow function giải quyết vấn đề này một cách tinh tế, khiến chúng trở nên lý tưởng cho event handler và callback trong React Native.

### #21. Làm thế nào để kết hợp đổi tên và giá trị mặc định khi destructuring object?
**Mức độ:** `Junior`

Cú pháp { property: newName = defaultValue } kết hợp cả hai tính năng. Dấu hai chấm đổi tên biến và dấu bằng đặt giá trị mặc định nếu thuộc tính là undefined. Ví dụ, { name: userName = 'Anonymous' } trích xuất name sang userName với 'Anonymous' làm giá trị mặc định. Kỹ thuật này thường được dùng để định nghĩa props tùy chọn trong React.

### #22. Toán tử optional chaining (?.) làm gì trong JavaScript?
**Mức độ:** `Junior`

Toán tử ?. cho phép truy cập một thuộc tính hoặc gọi một phương thức mà không gây lỗi nếu tham chiếu là null hoặc undefined. Thay vì ném TypeError, biểu thức trả về undefined. Điều này tránh các kiểm tra thủ công như obj && obj.prop && obj.prop.value. Rất hữu ích trong React Native để truy cập dữ liệu API có thể không đầy đủ hoặc props tùy chọn.

### #23. Làm thế nào để tạo một object với computed properties (thuộc tính được tính toán)?
**Mức độ:** `Junior`

Sử dụng cú pháp [expression] cho tên thuộc tính được tính toán. Biểu thức trong dấu ngoặc vuông được đánh giá và kết quả trở thành tên thuộc tính. Ví dụ, { [variable]: value } tạo một thuộc tính có tên là giá trị của variable. Cú pháp này hữu ích để tạo các object động, đặc biệt cho việc cập nhật state một phần trong React với setState.

### #24. Cú pháp shorthand để định nghĩa một phương thức trong object literal là gì?
**Mức độ:** `Junior`

Cú pháp shorthand methodName() {} cho phép định nghĩa một phương thức mà không cần từ khóa function. Thay vì { method: function() {} }, ta viết { method() {} }. Cú pháp này ngắn gọn hơn và thường được dùng để định nghĩa các phương thức trong các object JavaScript hiện đại. Nó tương đương với một hàm truyền thống với this riêng của nó.

### #25. Cú pháp shorthand thuộc tính { variable } làm gì trong object literal?
**Mức độ:** `Junior`

Cú pháp { variable } tương đương với { variable: variable }, tạo một thuộc tính có tên và giá trị giống hệt tên biến. Cú pháp viết tắt này giảm sự lặp lại và cải thiện khả năng đọc của code. Nó rất phổ biến trong JavaScript hiện đại, đặc biệt để tạo object từ các biến hiện có hoặc để trả về object trong các hàm.
