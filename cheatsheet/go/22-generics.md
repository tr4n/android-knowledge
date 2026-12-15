# 22. Generics

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#444** (`Senior`) — Type parameter trong Go là gì?
- **#445** (`Senior`) — Cú pháp đúng để khai báo một hàm generic đơn giản là gì?
- **#446** (`Senior`) — Constraint 'any' trong Go đại diện cho điều gì?
- **#447** (`Senior`) — Sự khác biệt chính giữa 'any' và 'comparable' với vai trò constraint là gì?
- **#448** (`Senior`) — Làm thế nào để khai báo một kiểu generic tùy chỉnh như stack?
- **#449** (`Senior`) — Suy luận kiểu trong ngữ cảnh generics là gì?
- **#450** (`Senior`) — Tại sao nên dùng constraint tùy chỉnh thay vì 'any'?
- **#451** (`Senior`) — Trong một hàm generic, lợi ích của việc dùng constraint ~[]E thay vì []E là gì?
- **#452** (`Senior`) — Làm thế nào để kết hợp nhiều constraint cho một type parameter?
- **#453** (`Senior`) — Điều gì xảy ra nếu một hàm generic được gọi với kiểu không thỏa mãn constraint?
- **#454** (`Senior`) — Tại sao không thể dùng type parameter trong định nghĩa phương thức của các kiểu không phải generic?
- **#455** (`Senior`) — Generics tác động thế nào đến kích thước binary đã biên dịch?
- **#456** (`Senior`) — Làm thế nào để triển khai một hàm generic chỉ hoạt động với các kiểu số?
- **#457** (`Senior`) — Cú pháp để tạo một union kiểu trong constraint là gì?
- **#458** (`Senior`) — Khi nào suy luận kiểu thất bại và cần chỉ định rõ ràng?
- **#459** (`Senior`) — Có thể dùng type parameter trong định nghĩa type alias không?
- **#460** (`Senior`) — Làm thế nào để xử lý type parameter trong các receiver method của một kiểu generic?
- **#461** (`Senior`) — Tại sao các toán tử như + hoặc < không hoạt động với constraint 'any'?
- **#462** (`Senior`) — Sự khác biệt giữa instantiation và invocation trong ngữ cảnh generics là gì?
- **#463** (`Senior`) — Làm thế nào để dùng reflection với các kiểu generic để lấy thông tin kiểu lúc chạy?

---

## Câu hỏi & Câu trả lời nhanh

### #444. Type parameter trong Go là gì?
**Mức độ:** `Senior`

Type parameter là một biến kiểu được sử dụng trong các định nghĩa hàm hoặc kiểu generic, được khai báo bên trong dấu ngoặc vuông. Nó cho phép viết mã có thể tái sử dụng hoạt động với các kiểu khác nhau mà không hy sinh type safety. Type parameter được khởi tạo với type argument cụ thể khi sử dụng, cho phép trình biên dịch xác minh tính nhất quán của kiểu tại thời điểm biên dịch thay vì lúc chạy.

### #445. Cú pháp đúng để khai báo một hàm generic đơn giản là gì?
**Mức độ:** `Senior`

Cú pháp đúng để khai báo một hàm generic sử dụng dấu ngoặc vuông ngay sau tên hàm để định nghĩa type parameter. Constraint any cho phép chấp nhận bất kỳ kiểu nào, tương tự interface{} nhưng với ngữ nghĩa rõ ràng hơn trong ngữ cảnh generics. Cú pháp này được giới thiệu trong Go 1.18 để cho phép lập trình generic trong khi vẫn duy trì sự đơn giản của ngôn ngữ.

### #446. Constraint 'any' trong Go đại diện cho điều gì?
**Mức độ:** `Senior`

Constraint any là một alias cho interface{} đại diện cho tập hợp tất cả các kiểu có thể có trong Go. Nó cho phép một type parameter chấp nhận bất kỳ kiểu nào mà không có giới hạn, mang lại sự linh hoạt tối đa. Mặc dù tiện lợi, việc sử dụng any đồng nghĩa với việc từ bỏ kiểm tra kiểu cụ thể và thường yêu cầu type assertion để truy cập các phương thức hoặc thuộc tính của kiểu cơ bản.

### #447. Sự khác biệt chính giữa 'any' và 'comparable' với vai trò constraint là gì?
**Mức độ:** `Senior`

Constraint comparable giới hạn type parameter ở các kiểu hỗ trợ toán tử so sánh bằng == và !=, trong khi any chấp nhận tất cả các kiểu. Sự phân biệt này rất quan trọng vì một số kiểu trong Go như slice, map và function không thể so sánh và sẽ gây lỗi biên dịch với comparable. Sử dụng comparable cho phép trình biên dịch đảm bảo các phép toán so sánh bằng là hợp lệ, điều cần thiết để triển khai các cấu trúc như set hoặc hàm tìm kiếm.

### #448. Làm thế nào để khai báo một kiểu generic tùy chỉnh như stack?
**Mức độ:** `Senior`

Để khai báo một kiểu generic, đặt type parameter trong dấu ngoặc vuông sau tên kiểu, trước định nghĩa cấu trúc. Cú pháp này cho phép tạo các cấu trúc dữ liệu tái sử dụng hoạt động với bất kỳ kiểu nào. Các phương thức gắn với kiểu cũng phải khai báo cùng type parameter trong chữ ký của chúng để duy trì tính nhất quán của kiểu.

### #449. Suy luận kiểu trong ngữ cảnh generics là gì?
**Mức độ:** `Senior`

Suy luận kiểu là khả năng của trình biên dịch Go tự động suy ra type argument của một hàm generic từ kiểu của các tham số được truyền vào, mà không cần chỉ định rõ ràng. Tính năng này cải thiện khả năng đọc của mã và giảm sự dài dòng, vì không cần viết Print[int](42) khi Print(42) là đủ. Suy luận hoạt động trong hầu hết các trường hợp nhưng có thể thất bại trong các tình huống mơ hồ khi kiểu không thể được suy ra từ ngữ cảnh.

### #450. Tại sao nên dùng constraint tùy chỉnh thay vì 'any'?
**Mức độ:** `Senior`

Constraint tùy chỉnh cho phép giới hạn các kiểu có thể chấp nhận trong khi đảm bảo sự sẵn có của một số phương thức hoặc thao tác. Khác với any vốn yêu cầu type assertion và mất type safety, một constraint như 'interface { String() string }' đảm bảo với trình biên dịch rằng phương thức String() có sẵn trên mọi kiểu hợp lệ. Điều này cải thiện độ an toàn của mã, ngăn lỗi runtime và làm cho ý định của nhà phát triển rõ ràng hơn.

### #451. Trong một hàm generic, lợi ích của việc dùng constraint ~[]E thay vì []E là gì?
**Mức độ:** `Senior`

Constraint ~[]E sử dụng phép xấp xỉ kiểu để chấp nhận không chỉ []E mà còn tất cả các kiểu có kiểu cơ bản là []E. Điều này khiến hàm generic tương thích với các kiểu custom được định nghĩa như 'type MyInts []int', cho phép khả năng tái sử dụng cao hơn. Không có dấu ngã, chỉ kiểu chính xác []E được chấp nhận, loại trừ các kiểu custom ngay cả khi chúng có cùng kiểu cơ bản, điều này hạn chế tính linh hoạt của hàm một cách không cần thiết.

### #452. Làm thế nào để kết hợp nhiều constraint cho một type parameter?
**Mức độ:** `Senior`

Để kết hợp nhiều constraint, hãy định nghĩa một interface mới nhúng các constraint mong muốn bằng cú pháp nhúng interface. Ví dụ, một constraint yêu cầu cả tính so sánh được và phương thức String() được khai báo là 'type Stringer interface { comparable; String() string }'. Dấu chấm phẩy phân tách các constraint được nhúng, tạo ra một giao yêu cầu kiểu phải thỏa mãn tất cả các constraint đồng thời.

### #453. Điều gì xảy ra nếu một hàm generic được gọi với kiểu không thỏa mãn constraint?
**Mức độ:** `Senior`

Trình biên dịch Go tạo ra một lỗi biên dịch rõ ràng cho biết kiểu được cung cấp không thỏa mãn constraint yêu cầu. Việc kiểm tra này diễn ra hoàn toàn tại thời điểm biên dịch, đảm bảo rằng không có vi phạm constraint nào có thể xảy ra lúc chạy. Đây là một trong những lợi thế lớn của generics Go so với việc dùng interface{}, vốn trì hoãn việc kiểm tra đến runtime và có thể gây panic nếu các kiểu không tương thích.

### #454. Tại sao không thể dùng type parameter trong định nghĩa phương thức của các kiểu không phải generic?
**Mức độ:** `Senior`

Go không cho phép thêm type parameter chỉ ở cấp phương thức của một kiểu không phải generic vì điều đó sẽ làm phức tạp đáng kể hệ thống kiểu và việc dispatch phương thức. Nếu một kiểu cần dùng generics, nó phải được khai báo là kiểu generic ngay từ định nghĩa. Hạn chế này đơn giản hóa việc triển khai trình biên dịch và tránh sự mơ hồ trong việc phân giải kiểu. Để đạt được hành vi tương tự, hãy biến kiểu thành generic hoặc dùng các hàm generic độc lập.

### #455. Generics tác động thế nào đến kích thước binary đã biên dịch?
**Mức độ:** `Senior`

Trình biên dịch Go sử dụng một cách tiếp cận lai gọi là 'stenciling', tạo ra mã chuyên biệt cho một số kiểu trong khi chia sẻ mã cho các kiểu khác, điều này có thể làm tăng kích thước binary ở mức vừa phải. Đối với các kiểu có cùng kích thước và bố cục bộ nhớ, mã có thể được chia sẻ, hạn chế tác động. Cách tiếp cận này mang lại sự cân bằng tốt giữa kích thước binary và hiệu năng, khác với C++ vốn tạo mã cho mỗi lần khởi tạo hoặc Java vốn dùng erasure với chi phí runtime.

### #456. Làm thế nào để triển khai một hàm generic chỉ hoạt động với các kiểu số?
**Mức độ:** `Senior`

Gói constraints từ thư viện chuẩn thử nghiệm cung cấp các constraint định nghĩa sẵn như Integer, Float và Signed để giới hạn type parameter ở các kiểu số. Ví dụ, 'func Sum[T constraints.Integer](values []T) T' đảm bảo rằng Sum chỉ chấp nhận các kiểu số nguyên. Các constraint này sử dụng một union các kiểu cơ bản với toán tử | để liệt kê tất cả các kiểu số hợp lệ, tránh phải liệt kê thủ công mỗi lần.

### #457. Cú pháp để tạo một union kiểu trong constraint là gì?
**Mức độ:** `Senior`

Union kiểu sử dụng toán tử pipe | để liệt kê nhiều kiểu có thể chấp nhận trong một constraint interface. Ví dụ, 'type IntOrString interface { int | string }' tạo ra một constraint chỉ chấp nhận int hoặc string. Union có thể kết hợp các kiểu cụ thể và phép xấp xỉ như '~int | ~string', và đặc biệt hữu ích để tạo các constraint chấp nhận một tập hợp giới hạn các kiểu cụ thể thay vì bất kỳ kiểu nào.

### #458. Khi nào suy luận kiểu thất bại và cần chỉ định rõ ràng?
**Mức độ:** `Senior`

Suy luận kiểu thất bại chủ yếu khi type parameter không xuất hiện trong các tham số của hàm hoặc khi có sự mơ hồ khiến trình biên dịch không thể suy ra kiểu một cách chắc chắn. Ví dụ, một hàm trả về một kiểu generic mà không nhận tham số thuộc kiểu đó yêu cầu chỉ định rõ ràng như 'Make[int]()', vì trình biên dịch không thể đoán được kiểu nào cần khởi tạo. Các tình huống mơ hồ với nhiều kiểu khả dĩ cũng yêu cầu chú thích rõ ràng để giải quyết sự mơ hồ.

### #459. Có thể dùng type parameter trong định nghĩa type alias không?
**Mức độ:** `Senior`

Go 1.23 đã giới thiệu hỗ trợ type parameter trong các type alias, cho phép tạo các alias generic như 'type Vector[T any] = []T'. Tính năng này giúp dễ dàng tạo các lối tắt cho các kiểu generic phức tạp và cải thiện khả năng đọc của mã. Trước Go 1.23, chỉ các kiểu được định nghĩa bằng 'type' không có '=' mới có thể là generic. Các alias generic đặc biệt hữu ích để tạo các từ đồng nghĩa biểu cảm hơn cho các kiểu generic thường dùng mà không cần giới thiệu một kiểu mới riêng biệt.

### #460. Làm thế nào để xử lý type parameter trong các receiver method của một kiểu generic?
**Mức độ:** `Senior`

Các phương thức của một kiểu generic phải khai báo lại cùng type parameter như kiểu trong receiver, nhưng không lặp lại constraint. Ví dụ, đối với 'type Stack[T any] struct{}', phương thức được viết là 'func (s *Stack[T]) Push(value T)' chứ không phải 'func (s *Stack[T any]) Push(value T)'. Các type parameter của kiểu có sẵn ngầm định trong tất cả các phương thức của nó mà không cần khai báo lại constraint. Không thể thêm type parameter mới chỉ ở cấp phương thức.

### #461. Tại sao các toán tử như + hoặc < không hoạt động với constraint 'any'?
**Mức độ:** `Senior`

Các toán tử số học và so sánh không phải là phương thức của interface mà là các thao tác nguyên thủy của ngôn ngữ đòi hỏi các kiểu cụ thể. Constraint any không bao hàm thao tác cụ thể nào vì nó đại diện cho tất cả các kiểu có thể, bao gồm cả những kiểu không hỗ trợ các toán tử này. Để dùng + hoặc <, cần các constraint cụ thể hơn như constraints.Ordered hoặc constraints.Integer để đảm bảo với trình biên dịch rằng các kiểu hỗ trợ các thao tác này, cho phép sử dụng chúng mà không cần type assertion.

### #462. Sự khác biệt giữa instantiation và invocation trong ngữ cảnh generics là gì?
**Mức độ:** `Senior`

Instantiation là quá trình chỉ định type argument để tạo ra một phiên bản cụ thể của một hàm hoặc kiểu generic, như 'Print[int]' tạo ra một phiên bản của Print cho int. Invocation là việc gọi thực tế hàm đã được khởi tạo này với các giá trị cụ thể. Hai bước này có thể được tách ra bằng cách lưu hàm đã khởi tạo vào một biến, hoặc kết hợp trong một lời gọi trực tiếp như 'Print[int](42)' nơi instantiation và invocation xảy ra đồng thời.

### #463. Làm thế nào để dùng reflection với các kiểu generic để lấy thông tin kiểu lúc chạy?
**Mức độ:** `Senior`

Reflection hoạt động bình thường với các kiểu generic đã được khởi tạo vì mỗi lần khởi tạo tạo ra một kiểu cụ thể mà reflect.TypeOf() có thể kiểm tra. Tuy nhiên, thông tin về các type parameter ban đầu bị mất sau khi khởi tạo và không thể truy cập qua reflection. Ví dụ, reflect.TypeOf() trên một 'Stack[int]' đã khởi tạo tiết lộ cấu trúc với '[]int' nhưng không cho biết T là type parameter ban đầu. Để bảo toàn thông tin type parameter, phải dùng các kỹ thuật như truyền reflect.Type làm tham số bổ sung hoặc dùng type token rõ ràng.
