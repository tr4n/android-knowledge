# 01. Nền tảng JavaScript

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt chính giữa let và var là gì?
- **#2** (`Junior`) — Nên dùng khai báo nào cho giá trị không thay đổi?
- **#3** (`Junior`) — Kiểu dữ liệu nào của JavaScript không phải là kiểu nguyên thủy?
- **#4** (`Junior`) — typeof null trả về gì trong JavaScript?
- **#5** (`Junior`) — Sự khác biệt giữa == và === là gì?
- **#6** (`Junior`) — Giá trị nào được coi là falsy trong JavaScript?
- **#7** (`Junior`) — Vòng lặp này in ra gì: `for (var i = 0; i < 3; i++) { setTimeout(() => console.log(i)); }`?
- **#8** (`Junior`) — Biểu thức nào chỉ trả về true khi value là NaN?
- **#9** (`Junior`) — Giá trị của `this` trong arrow function là gì?
- **#10** (`Junior`) — Khi nào nên tránh sử dụng arrow function?
- **#11** (`Junior`) — Cú pháp nào định nghĩa arrow function với một tham số?
- **#12** (`Junior`) — Arrow function trả về giá trị ngầm định như thế nào?
- **#13** (`Junior`) — Điều gì quyết định giá trị của this bên trong một hàm truyền thống?
- **#14** (`Junior`) — Làm thế nào để trích xuất thuộc tính x và y từ đối tượng point?
- **#15** (`Junior`) — Làm thế nào để đổi tên biến khi destructuring?
- **#16** (`Junior`) — Làm thế nào để đặt giá trị mặc định khi destructuring?
- **#17** (`Junior`) — Làm thế nào để destructuring mảng để lấy hai phần tử đầu tiên?
- **#18** (`Junior`) — Destructuring mang lại lợi thế gì trong tham số hàm?
- **#19** (`Junior`) — Toán tử spread `...` làm gì với mảng?
- **#20** (`Junior`) — Làm thế nào để sao chép đối tượng với toán tử spread?
- **#21** (`Junior`) — Sự khác biệt giữa toán tử spread và rest là gì?
- **#22** (`Junior`) — Làm thế nào để bắt các đối số còn lại của hàm?
- **#23** (`Junior`) — Closure trong JavaScript là gì?
- **#24** (`Junior`) — Trường hợp sử dụng thực tế của closure là gì?
- **#25** (`Junior`) — Tại sao closure có thể gây ra vấn đề về bộ nhớ?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt chính giữa let và var là gì?
**Mức độ:** `Junior`

let khai báo một biến có phạm vi khối, nghĩa là nó chỉ tồn tại trong khối nơi nó được định nghĩa (giữa các dấu ngoặc nhọn). var có phạm vi hàm, điều này có thể gây ra lỗi không mong muốn vì biến có thể truy cập trong toàn bộ hàm. Sử dụng let mặc định giúp tránh các vấn đề hoisting và rò rỉ biến trong vòng lặp hoặc câu lệnh điều kiện.

### #2. Nên dùng khai báo nào cho giá trị không thay đổi?
**Mức độ:** `Junior`

const cho phép khai báo một hằng số mà tham chiếu của nó không thể được gán lại. Điều này cải thiện tính dễ đọc của mã bằng cách chỉ rõ ý định và ngăn chặn các sửa đổi vô tình. Lưu ý rằng với đối tượng và mảng, const chỉ ngăn việc gán lại tham chiếu, không ngăn việc thay đổi nội dung. Đây là phương pháp tốt nhất để khai báo các giá trị bất biến.

### #3. Kiểu dữ liệu nào của JavaScript không phải là kiểu nguyên thủy?
**Mức độ:** `Junior`

Object là kiểu duy nhất không phải nguyên thủy trong JavaScript. Các kiểu nguyên thủy bao gồm string, number, boolean, null, undefined, symbol và bigint. Object được lưu trữ theo tham chiếu trong bộ nhớ, trong khi các kiểu nguyên thủy được lưu trữ theo giá trị. Điều này có nghĩa là việc sửa đổi một object sẽ ảnh hưởng đến tất cả các tham chiếu đến nó, trong khi sao chép một giá trị nguyên thủy sẽ tạo ra một giá trị mới độc lập.

### #4. typeof null trả về gì trong JavaScript?
**Mức độ:** `Junior`

typeof null trả về "object", đây thực chất là một lỗi lịch sử trong JavaScript mà chưa bao giờ được sửa vì lý do tương thích. null về mặt kỹ thuật là một kiểu nguyên thủy đại diện cho sự vắng mặt có chủ đích của giá trị. Để kiểm tra xem một giá trị có thực sự là null hay không, cần sử dụng so sánh nghiêm ngặt với ===. Điểm đặc biệt này có thể gây nhầm lẫn khi kiểm tra kiểu dữ liệu.

### #5. Sự khác biệt giữa == và === là gì?
**Mức độ:** `Junior`

Toán tử === thực hiện so sánh nghiêm ngặt không chuyển đổi kiểu, trong khi == thực hiện so sánh có ép kiểu. Ví dụ, 5 == "5" trả về true vì == chuyển đổi chuỗi thành số, nhưng 5 === "5" trả về false vì các kiểu khác nhau. Sử dụng === mặc định được khuyến nghị để tránh hành vi không mong muốn và làm cho mã dễ dự đoán hơn.

### #6. Giá trị nào được coi là falsy trong JavaScript?
**Mức độ:** `Junior`

Chuỗi rỗng là falsy, giống như false, 0, -0, 0n, null, undefined và NaN (cộng thêm document.all, tồn tại vì lý do lịch sử). Các giá trị này trở thành false trong ngữ cảnh boolean như điều kiện if. Mọi giá trị khác đều là truthy, kể cả mảng rỗng, đối tượng rỗng và chuỗi "0", điều này khiến chúng trở thành một cái bẫy phổ biến trong các điều kiện.

### #7. Vòng lặp này in ra gì: `for (var i = 0; i < 3; i++) { setTimeout(() => console.log(i)); }`?
**Mức độ:** `Junior`

var có phạm vi hàm (function-scoped), nên vòng lặp chỉ có một biến i duy nhất được dùng chung bởi mọi callback. Các callback chỉ chạy sau khi vòng lặp kết thúc, lúc đó i đã bằng 3, nên 3 được in ra ba lần. Khi khai báo biến đếm bằng let, mỗi vòng lặp tạo ra một binding mới, và cùng đoạn mã đó sẽ in ra 0, 1 và 2.

### #8. Biểu thức nào chỉ trả về true khi value là NaN?
**Mức độ:** `Junior`

NaN là giá trị duy nhất trong JavaScript không bằng chính nó, nên so sánh nó bằng === hoặc == luôn trả về false. Hàm toàn cục isNaN chuyển đổi đối số thành số trước, nên isNaN("abc") trả về true. typeof NaN trả về "number". Number.isNaN không thực hiện chuyển đổi nào và chỉ trả về true với chính NaN.

### #9. Giá trị của `this` trong arrow function là gì?
**Mức độ:** `Junior`

Arrow function không có ngữ cảnh

### #10. Khi nào nên tránh sử dụng arrow function?
**Mức độ:** `Junior`

Arrow function không nên được sử dụng làm phương thức của đối tượng vì chúng không có this riêng. Trong phương thức đối tượng, this phải tham chiếu đến chính đối tượng đó, nhưng arrow function sẽ kế thừa this từ phạm vi cha. Ngoài ra, arrow function không thể được sử dụng làm constructor và không có quyền truy cập vào đối tượng arguments. Nên ưu tiên hàm truyền thống cho phương thức đối tượng và constructor.

### #11. Cú pháp nào định nghĩa arrow function với một tham số?
**Mức độ:** `Junior`

Đối với arrow function có một tham số duy nhất, dấu ngoặc đơn quanh tham số là tùy chọn, cho phép cú pháp ngắn gọn hơn. Hình thức này rất phổ biến trong các phương thức mảng như map hoặc filter. Nếu hàm không có tham số hoặc có nhiều tham số, dấu ngoặc đơn là bắt buộc. Lưu ý rằng nếu tham số sử dụng destructuring, dấu ngoặc đơn lại trở nên cần thiết.

### #12. Arrow function trả về giá trị ngầm định như thế nào?
**Mức độ:** `Junior`

Arrow function cho phép trả về ngầm định khi thân hàm là một biểu thức duy nhất không có dấu ngoặc nhọn. Biểu thức được tự động đánh giá và trả về. Cú pháp ngắn gọn này rất tiện lợi cho các hàm ngắn. Nếu thân hàm chứa dấu ngoặc nhọn, return phải được sử dụng một cách rõ ràng. Để trả về một object literal, cần bọc nó trong dấu ngoặc đơn để tránh nhầm lẫn với khối mã.

### #13. Điều gì quyết định giá trị của this bên trong một hàm truyền thống?
**Mức độ:** `Junior`

Hàm truyền thống nhận giá trị this tại thời điểm gọi. Khi được gọi dưới dạng obj.method(), this là obj. Khi được gọi như một hàm thông thường, this là undefined ở strict mode và là đối tượng toàn cục trong trường hợp còn lại. call, apply và bind đặt giá trị này một cách tường minh. Arrow function là ngoại lệ: chúng lấy this từ phạm vi nơi chúng được viết.

### #14. Làm thế nào để trích xuất thuộc tính x và y từ đối tượng point?
**Mức độ:** `Junior`

Destructuring đối tượng cho phép trích xuất nhiều thuộc tính trong một câu lệnh bằng cú pháp dấu ngoặc nhọn. Tên biến phải khớp với tên thuộc tính của đối tượng. Cú pháp này rất dễ đọc và tránh lặp lại tên đối tượng. Có thể đổi tên biến, đặt giá trị mặc định, hoặc destructuring các đối tượng lồng nhau để truy cập thuộc tính sâu.

### #15. Làm thế nào để đổi tên biến khi destructuring?
**Mức độ:** `Junior`

Cú pháp destructuring cho phép đổi tên biến bằng cách sử dụng dấu hai chấm sau tên thuộc tính. Phần bên trái là tên thuộc tính trong đối tượng, phần bên phải là tên biến mới. Điều này hữu ích để tránh xung đột tên hoặc sử dụng tên mô tả hơn trong ngữ cảnh cục bộ. Kỹ thuật này cũng hoạt động với giá trị mặc định bằng cách kết hợp cả hai cú pháp.

### #16. Làm thế nào để đặt giá trị mặc định khi destructuring?
**Mức độ:** `Junior`

Destructuring cho phép đặt giá trị mặc định bằng toán tử gán = sau tên biến. Nếu thuộc tính không tồn tại hoặc là undefined trong đối tượng nguồn, giá trị mặc định sẽ được sử dụng. Kỹ thuật này đặc biệt hữu ích để xử lý các thuộc tính tùy chọn trong đối tượng cấu hình hoặc tham số hàm. Giá trị mặc định có thể kết hợp với việc đổi tên biến.

### #17. Làm thế nào để destructuring mảng để lấy hai phần tử đầu tiên?
**Mức độ:** `Junior`

Destructuring mảng sử dụng dấu ngoặc vuông và trích xuất các phần tử theo thứ tự. Khác với destructuring đối tượng sử dụng tên thuộc tính, destructuring mảng dựa trên vị trí. Có thể bỏ qua các phần tử bằng cách để trống dấu phẩy, hoặc sử dụng rest operator để bắt các phần tử còn lại. Cú pháp này thường được sử dụng với các hàm trả về nhiều giá trị dưới dạng mảng.

### #18. Destructuring mang lại lợi thế gì trong tham số hàm?
**Mức độ:** `Junior`

Destructuring tham số hàm giúp mã dễ đọc hơn bằng cách làm rõ các thuộc tính được mong đợi mà không cần trích xuất chúng trong thân hàm. Điều này tự nhiên ghi nhận giao diện hàm và cho phép dễ dàng đặt giá trị mặc định cho mỗi thuộc tính. Cách tiếp cận này đặc biệt hữu ích cho các hàm có đối tượng cấu hình phức tạp, tránh truyền nhiều đối số riêng lẻ.

### #19. Toán tử spread `...` làm gì với mảng?
**Mức độ:** `Junior`

Toán tử spread

### #20. Làm thế nào để sao chép đối tượng với toán tử spread?
**Mức độ:** `Junior`

Toán tử spread cho phép tạo một bản sao nông của đối tượng bằng cách mở rộng các thuộc tính của nó vào một đối tượng mới. Kỹ thuật này tạo một tham chiếu mới, nên việc sửa đổi bản sao không ảnh hưởng đến bản gốc đối với các thuộc tính nguyên thủy. Lưu ý rằng đây là bản sao nông: các đối tượng lồng nhau vẫn chia sẻ cùng tham chiếu. Cú pháp này cũng hữu ích để gộp đối tượng hoặc ghi đè một số thuộc tính.

### #21. Sự khác biệt giữa toán tử spread và rest là gì?
**Mức độ:** `Junior`

Cả hai đều dùng ba dấu chấm, nhưng theo hai hướng ngược nhau. Spread mở rộng một iterable hoặc một đối tượng tại nơi cần các giá trị: array literal, object literal và lời gọi hàm. Rest thu thập những gì còn lại: các đối số thừa vào một mảng, các phần tử mảng còn lại vào một mảng, và các thuộc tính còn lại của đối tượng vào một đối tượng mới.

### #22. Làm thế nào để bắt các đối số còn lại của hàm?
**Mức độ:** `Junior`

Rest parameter trong tham số hàm cho phép bắt tất cả các đối số còn lại vào một mảng. Nó phải luôn là tham số cuối cùng và được thêm ba dấu chấm phía trước. Cú pháp này thay thế đối tượng arguments cũ vốn không phải là mảng thực sự. Rest parameter là mảng thực sự với tất cả các phương thức có sẵn như map, filter hoặc reduce. Rất hữu ích để tạo hàm với số lượng đối số thay đổi.

### #23. Closure trong JavaScript là gì?
**Mức độ:** `Junior`

Closure là một hàm giữ quyền truy cập vào các biến từ phạm vi cha ngay cả sau khi hàm cha đã thực thi xong. Điều này tạo ra một môi trường từ vựng bền vững. Closure được sử dụng để tạo các hàm riêng tư, factory function, hoặc triển khai mẫu module. Chúng cho phép đóng gói dữ liệu và là nền tảng trong lập trình hàm JavaScript. Mỗi hàm tạo closure riêng với các biến được bắt giữ.

### #24. Trường hợp sử dụng thực tế của closure là gì?
**Mức độ:** `Junior`

Closure cho phép tạo các biến riêng tư không thể truy cập từ bên ngoài, tương tự như đóng gói trong lập trình hướng đối tượng. Một hàm bên ngoài có thể định nghĩa các biến và trả về các hàm bên trong có quyền truy cập vào chúng. Các biến này vẫn nằm trong bộ nhớ nhưng chỉ có thể được sửa đổi thông qua các hàm được trả về. Đây là nền tảng của mẫu module và cho phép tạo các giao diện công khai kiểm soát quyền truy cập vào dữ liệu riêng tư.

### #25. Tại sao closure có thể gây ra vấn đề về bộ nhớ?
**Mức độ:** `Junior`

Closure duy trì các tham chiếu đến biến từ phạm vi cha, điều này ngăn garbage collector giải phóng bộ nhớ ngay cả khi không còn cần thiết ở nơi khác. Nếu một closure được giữ lâu và tham chiếu nhiều dữ liệu, nó có thể tạo ra rò rỉ bộ nhớ. Để tránh điều này, cần giải phóng các tham chiếu không cần thiết hoặc tránh bắt giữ nhiều biến hơn mức cần thiết. Closure trong các trình xử lý sự kiện đặc biệt dễ gây ra vấn đề này.
