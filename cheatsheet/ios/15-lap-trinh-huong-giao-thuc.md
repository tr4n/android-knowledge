# 15. Lập trình hướng giao thức

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#288** (`Mid-level`) — Protocol trong Swift là gì?
- **#289** (`Mid-level`) — Sự tuân thủ protocol là gì?
- **#290** (`Mid-level`) — Protocol extension là gì?
- **#291** (`Mid-level`) — Làm thế nào để định nghĩa một protocol với thuộc tính bắt buộc?
- **#292** (`Mid-level`) — Kế thừa protocol là gì?
- **#293** (`Mid-level`) — Tại sao sử dụng triển khai mặc định trong extensions?
- **#294** (`Mid-level`) — Protocol composition là gì và khi nào dùng nó?
- **#295** (`Mid-level`) — Associated type trong một protocol là gì?
- **#296** (`Mid-level`) — Vai trò của where clause với associated types là gì?
- **#297** (`Mid-level`) — Làm thế nào để dùng protocol như một kiểu thay vì như một ràng buộc generic?
- **#298** (`Mid-level`) — Tại sao kết hợp value type với protocol thay vì dùng class?
- **#299** (`Mid-level`) — Protocol generic khác với protocol đơn giản như thế nào?
- **#300** (`Mid-level`) — Lợi thế chính của Protocol-Oriented Programming so với OOP là gì?
- **#301** (`Mid-level`) — Làm thế nào để xử lý sự mơ hồ khi hai protocol định nghĩa cùng một phương thức?
- **#302** (`Mid-level`) — Khi nào nên dùng Self requirement trong một protocol?
- **#303** (`Mid-level`) — Làm thế nào để triển khai type erasure cho một protocol có associated type?
- **#304** (`Mid-level`) — Vấn đề gì phát sinh khi một protocol có cả Self requirement và associated type?
- **#305** (`Mid-level`) — Protocol có conditional conformance cải thiện tính linh hoạt như thế nào?
- **#306** (`Mid-level`) — Khi nào chọn giữa protocol có generic parameter và protocol có associated type?
- **#307** (`Mid-level`) — Đâu là sự thỏa hiệp tốt nhất giữa POP và OOP trong thực tế?

---

## Câu hỏi & Câu trả lời nhanh

### #288. Protocol trong Swift là gì?
**Mức độ:** `Mid-level`

Một protocol định nghĩa một tập hợp các thuộc tính và phương thức mà một kiểu phải triển khai. Nó hoạt động như một hợp đồng giữa protocol và các kiểu tuân thủ. Protocol cho phép định nghĩa interface mà không áp đặt hệ thống phân cấp kế thừa, thúc đẩy tính kết hợp và khả năng tái sử dụng mã.

### #289. Sự tuân thủ protocol là gì?
**Mức độ:** `Mid-level`

Sự tuân thủ có nghĩa là một kiểu (class, struct hoặc enum) triển khai tất cả các thuộc tính và phương thức mà protocol yêu cầu. Một kiểu có thể tuân thủ nhiều protocol cùng lúc. Sự tuân thủ thiết lập một mối quan hệ kiểu độc lập với kế thừa.

### #290. Protocol extension là gì?
**Mức độ:** `Mid-level`

Một protocol extension cung cấp các triển khai mặc định cho các phương thức của protocol. Tất cả các kiểu tuân thủ đều nhận được các triển khai này một cách tự động mà không cần định nghĩa lại. Điều này thúc đẩy việc tái sử dụng mã và giảm đáng kể boilerplate.

### #291. Làm thế nào để định nghĩa một protocol với thuộc tính bắt buộc?
**Mức độ:** `Mid-level`

Các thuộc tính của protocol được khai báo bằng var và chỉ định get hoặc get/set. Điều quan trọng cần lưu ý là protocol không định nghĩa thuộc tính là stored hay computed, mà chỉ định nghĩa interface của nó. Các kiểu tuân thủ phải triển khai các thuộc tính này theo nhu cầu của chúng.

### #292. Kế thừa protocol là gì?
**Mức độ:** `Mid-level`

Một protocol có thể kế thừa từ một hoặc nhiều protocol, tiếp nhận tất cả requirements của chúng. Các kiểu tuân thủ protocol con cũng phải thỏa mãn requirements của protocol cha. Điều này cho phép xây dựng các hệ thống phân cấp hợp đồng tăng tiến mà không phụ thuộc vào kế thừa lớp.

### #293. Tại sao sử dụng triển khai mặc định trong extensions?
**Mức độ:** `Mid-level`

Các triển khai mặc định giảm boilerplate vì các kiểu tuân thủ không cần định nghĩa lại các phương thức. Điều này cải thiện khả năng bảo trì: thay đổi triển khai mặc định sẽ cập nhật tất cả các kiểu tuân thủ. Các triển khai mặc định cũng giúp dễ dàng thêm tính năng mới mà không phá vỡ mã hiện có.

### #294. Protocol composition là gì và khi nào dùng nó?
**Mức độ:** `Mid-level`

Protocol composition kết hợp nhiều protocol thành một kiểu duy nhất bằng toán tử &. Sử dụng composition cho phép định nghĩa các kiểu linh hoạt thỏa mãn nhiều hợp đồng. Điều này đặc biệt hữu ích cho các tham số hàm hoặc thuộc tính cần nhiều capabilities cùng lúc mà không tạo ra hệ thống phân cấp phức tạp.

### #295. Associated type trong một protocol là gì?
**Mức độ:** `Mid-level`

Một associated type là một kiểu generic có tên bên trong một protocol. Nó cho phép các kiểu tuân thủ chỉ định kiểu cụ thể của riêng chúng cho vai trò đó. Khác với generic parameters, associated types được giải quyết tại thời điểm khai báo tuân thủ. Sử dụng associatedtype mang lại sự linh hoạt hơn so với việc truyền các kiểu dưới dạng tham số.

### #296. Vai trò của where clause với associated types là gì?
**Mức độ:** `Mid-level`

Một where clause áp đặt các ràng buộc bổ sung lên associated types. Nó cho phép chỉ định các điều kiện mà các kiểu liên kết phải thỏa mãn. Sử dụng where clauses làm cho protocol biểu cảm hơn và cho phép các triển khai chuyên biệt dựa trên thuộc tính của kiểu liên kết, cải thiện độ an toàn kiểu.

### #297. Làm thế nào để dùng protocol như một kiểu thay vì như một ràng buộc generic?
**Mức độ:** `Mid-level`

Sử dụng protocol trực tiếp như một kiểu biến hoặc tham số cho phép sự linh hoạt động. Tuy nhiên, điều này hạn chế quyền truy cập vào associated types và Self requirements. Các protocol có associated types không thể được dùng trực tiếp như kiểu; cần phải dùng generics hoặc type erasure. Đây là sự đánh đổi giữa tính linh hoạt và khả năng biểu đạt của hệ thống kiểu.

### #298. Tại sao kết hợp value type với protocol thay vì dùng class?
**Mức độ:** `Mid-level`

Kết hợp struct với protocol mang lại nhiều lợi ích: quản lý bộ nhớ tự động mà không cần đếm tham chiếu, ngữ nghĩa giá trị dễ đoán và an toàn hơn, hiệu năng cải thiện nhờ cấp phát trên stack, và tránh các vấn đề chia sẻ mutable state. Cách tiếp cận này thúc đẩy lập trình hàm và giảm các lỗi liên quan đến tác dụng phụ.

### #299. Protocol generic khác với protocol đơn giản như thế nào?
**Mức độ:** `Mid-level`

Protocol generic sử dụng các tham số generic trực tiếp trong định nghĩa của chúng, trong khi protocol đơn giản chỉ dùng associated types. Tham số generic mang lại sự linh hoạt hơn tại thời điểm biên dịch nhưng làm cho cú pháp phức tạp hơn. Sử dụng protocol generic cho phép chỉ định kiểu tại thời điểm sử dụng, trong khi associated type được chỉ định trong quá trình conformance.

### #300. Lợi thế chính của Protocol-Oriented Programming so với OOP là gì?
**Mức độ:** `Mid-level`

Lập trình hướng giao thức ưu tiên tính kết hợp hơn kế thừa, tránh các hệ thống phân cấp phức tạp và mong manh. Protocol cho phép tạo các hợp đồng linh hoạt mà bất kỳ kiểu nào cũng có thể thỏa mãn, giảm sự ràng buộc và cải thiện khả năng kiểm thử. Ngoài ra, value type được ưu tiên hơn class, mang lại độ an toàn và hiệu năng tốt hơn.

### #301. Làm thế nào để xử lý sự mơ hồ khi hai protocol định nghĩa cùng một phương thức?
**Mức độ:** `Mid-level`

Khi hai protocol yêu cầu cùng một phương thức, kiểu tuân thủ phải triển khai một phiên bản duy nhất thỏa mãn cả hai hợp đồng. Swift giải quyết sự mơ hồ tại thời điểm biên dịch bằng cách xác minh tính tương thích của triển khai với cả hai chữ ký. Sử dụng các protocol extension có mục tiêu với where clauses cho phép cung cấp các triển khai khác nhau tùy theo ngữ cảnh.

### #302. Khi nào nên dùng Self requirement trong một protocol?
**Mức độ:** `Mid-level`

Sử dụng Self requirement khi một phương thức của protocol phải trả về hoặc nhận một thể hiện cùng kiểu cụ thể với kiểu tuân thủ. Nó hữu ích cho method chaining hoặc các toán tử so sánh. Self requirement ngăn việc dùng protocol như một kiểu existential, nhưng cho phép độ an toàn kiểu mạnh hơn và các API biểu cảm hơn.

### #303. Làm thế nào để triển khai type erasure cho một protocol có associated type?
**Mức độ:** `Mid-level`

Type erasure bọc các kiểu tuân thủ trong một wrapper che giấu kiểu cụ thể của chúng. Điều này cho phép dùng một protocol có associated type như một kiểu existential. Tạo một container generic lưu trữ giá trị thực một cách riêng tư và phơi bày một interface chung cho phép truyền các kiểu khác nhau một cách thống nhất. Nó hữu ích khi cần tính không đồng nhất.

### #304. Vấn đề gì phát sinh khi một protocol có cả Self requirement và associated type?
**Mức độ:** `Mid-level`

Có cả Self requirement và associated type khiến protocol không thể dùng như một kiểu existential. Không thể tạo một mảng hay collection chứa các thể hiện của các kiểu khác nhau tuân thủ protocol này. Giải pháp là sử dụng type erasure hoặc xem xét lại thiết kế, ưu tiên các protocol tổng quát hơn mà không có các ràng buộc kép này.

### #305. Protocol có conditional conformance cải thiện tính linh hoạt như thế nào?
**Mức độ:** `Mid-level`

Conditional conformance cho phép một kiểu generic tuân thủ một protocol chỉ khi các tham số generic của nó thỏa mãn một số điều kiện nhất định. Ví dụ, một mảng tuân thủ Equatable chỉ khi phần tử của nó cũng vậy. Điều này tạo ra các API chi tiết hơn và tránh các triển khai không cần thiết. Sử dụng where clauses cho các conformance có điều kiện cải thiện đáng kể tính kết hợp.

### #306. Khi nào chọn giữa protocol có generic parameter và protocol có associated type?
**Mức độ:** `Mid-level`

Sử dụng generic parameter khi kiểu được biết trước conformance và muốn cú pháp gọi rõ ràng hơn. Sử dụng associated type khi mỗi triển khai chọn kiểu riêng của mình và ưu tiên tính linh hoạt. Generic parameters mang lại nhiều quyền kiểm soát hơn ở ngữ cảnh sử dụng, trong khi associated types để mỗi triển khai tự quyết định. Lựa chọn phụ thuộc vào ai kiểm soát kiểu tốt hơn.

### #307. Đâu là sự thỏa hiệp tốt nhất giữa POP và OOP trong thực tế?
**Mức độ:** `Mid-level`

Sự thỏa hiệp tốt nhất sử dụng protocol làm cấu trúc mã chính, ưu tiên value type và tính kết hợp, đồng thời giữ lại class cho các trường hợp cần tham chiếu hoặc vòng đời phức tạp. Kết hợp POP cho trừu tượng, protocol generic cho tính linh hoạt, và value type theo mặc định tạo ra mã dễ bảo trì và hiệu năng cao. Điều chỉnh cách tiếp cận theo ngữ cảnh cụ thể cải thiện chất lượng tổng thể.
