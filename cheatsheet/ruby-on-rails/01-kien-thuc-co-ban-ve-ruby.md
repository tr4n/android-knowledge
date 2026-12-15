# 01. Kiến thức cơ bản về Ruby

- **Công nghệ:** Ruby on Rails (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 25 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Ruby on Rails](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Sự khác biệt giữa biến cục bộ và biến instance trong Ruby là gì?
- **#2** (`Junior`) — Làm thế nào để khai báo một hằng số trong Ruby và quy ước đặt tên của nó là gì?
- **#3** (`Junior`) — Kết quả của biểu thức 5 / 2 trong Ruby là gì và làm thế nào để có kết quả thập phân?
- **#4** (`Junior`) — Sự khác biệt giữa một Symbol (:name) và một String ("name") trong Ruby là gì?
- **#5** (`Junior`) — Phép nội suy chuỗi (string interpolation) hoạt động như thế nào trong Ruby?
- **#6** (`Junior`) — Sự khác biệt giữa nil và false trong Ruby là gì?
- **#7** (`Junior`) — Làm thế nào để tạo một Array trong Ruby và truy cập các phần tử của nó?
- **#8** (`Junior`) — Làm thế nào để tạo và thao tác với một Hash trong Ruby?
- **#9** (`Junior`) — Sự khác biệt giữa if và unless trong Ruby là gì?
- **#10** (`Junior`) — Câu lệnh case/when hoạt động như thế nào trong Ruby?
- **#11** (`Junior`) — Làm thế nào để định nghĩa một method với tham số mặc định trong Ruby?
- **#12** (`Junior`) — return ngầm định hoạt động như thế nào trong Ruby?
- **#13** (`Junior`) — block trong Ruby là gì và làm thế nào để truyền nó vào một method?
- **#14** (`Junior`) — Sự khác biệt giữa Proc và lambda trong Ruby là gì?
- **#15** (`Junior`) — Làm thế nào để sử dụng toán tử splat (*) trong Ruby?
- **#16** (`Junior`) — Phương thức each hoạt động như thế nào để lặp qua một collection trong Ruby?
- **#17** (`Junior`) — Sự khác biệt giữa map và each trong Ruby là gì?
- **#18** (`Junior`) — Làm thế nào để sử dụng select và reject để lọc một collection trong Ruby?
- **#19** (`Junior`) — Phương thức reduce (inject) hoạt động như thế nào trong Ruby?
- **#20** (`Junior`) — Làm thế nào để sử dụng toán tử ba ngôi và các bộ điều chỉnh điều kiện trong Ruby?
- **#21** (`Junior`) — Sự khác biệt giữa các toán tử && / || và and / or trong Ruby là gì?
- **#22** (`Junior`) — Làm thế nào để sử dụng safe navigation operator (&.) trong Ruby?
- **#23** (`Junior`) — Làm thế nào để tạo và sử dụng một Range trong Ruby?
- **#24** (`Junior`) — Làm thế nào để chuyển đổi String thành Symbol và ngược lại trong Ruby?
- **#25** (`Junior`) — Làm thế nào để sử dụng keyword arguments trong Ruby?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Sự khác biệt giữa biến cục bộ và biến instance trong Ruby là gì?
**Mức độ:** `Junior`

Biến cục bộ bắt đầu bằng chữ thường hoặc dấu gạch dưới và chỉ có thể truy cập trong phạm vi của nó (method hoặc block). Biến instance bắt đầu bằng @ và có thể truy cập trong tất cả các method của đối tượng, tồn tại suốt vòng đời của instance. Sự phân biệt này là nền tảng cho việc quản lý trạng thái trong các đối tượng Ruby.

### #2. Làm thế nào để khai báo một hằng số trong Ruby và quy ước đặt tên của nó là gì?
**Mức độ:** `Junior`

Trong Ruby, một hằng số được khai báo bằng tên bắt đầu bằng chữ in hoa. Theo quy ước, các hằng số được viết theo SCREAMING_SNAKE_CASE (ví dụ: MAX_SIZE = 100). Ruby phát ra một warning nếu hằng số bị thay đổi, nhưng không ngăn chặn điều đó như các ngôn ngữ khác.

### #3. Kết quả của biểu thức 5 / 2 trong Ruby là gì và làm thế nào để có kết quả thập phân?
**Mức độ:** `Junior`

Trong Ruby, phép chia giữa hai số nguyên (Integer) trả về một số nguyên (5 / 2 = 2). Để có kết quả thập phân, ít nhất một toán hạng phải là Float: 5.0 / 2 hoặc 5 / 2.0 hoặc 5.to_f / 2. Quy tắc này tuân theo nguyên tắc chia số nguyên có trong nhiều ngôn ngữ.

### #4. Sự khác biệt giữa một Symbol (:name) và một String ("name") trong Ruby là gì?
**Mức độ:** `Junior`

Một Symbol là bất biến và duy nhất trong bộ nhớ: tất cả các lần xuất hiện của :name đều trỏ đến cùng một đối tượng. Một String là khả biến và mỗi lần xuất hiện tạo ra một đối tượng mới. Symbol hiệu quả hơn cho các key của Hash và các định danh vì chúng tiêu tốn ít bộ nhớ hơn và so sánh nhanh hơn.

### #5. Phép nội suy chuỗi (string interpolation) hoạt động như thế nào trong Ruby?
**Mức độ:** `Junior`

Phép nội suy chuỗi trong Ruby sử dụng cú pháp #{expression} bên trong một String được giới hạn bởi dấu nháy kép. Biểu thức được đánh giá và kết quả của nó được tự động chuyển đổi thành String thông qua to_s. Dấu nháy đơn không hỗ trợ nội suy và xử lý nội dung theo nghĩa đen.

### #6. Sự khác biệt giữa nil và false trong Ruby là gì?
**Mức độ:** `Junior`

Trong Ruby, nil đại diện cho sự vắng mặt của giá trị (tương đương với null trong các ngôn ngữ khác), trong khi false là một giá trị boolean rõ ràng. Cả hai đều được coi là falsy trong các điều kiện, nhưng nil.class trả về NilClass và false.class trả về FalseClass. Tất cả các giá trị khác, bao gồm 0 và chuỗi rỗng, đều là truthy.

### #7. Làm thế nào để tạo một Array trong Ruby và truy cập các phần tử của nó?
**Mức độ:** `Junior`

Một Array trong Ruby được tạo bằng dấu ngoặc vuông: arr = [1, 2, 3] hoặc Array.new. Truy cập phần tử bằng chỉ số (gốc 0): arr[0] trả về phần tử đầu tiên. Chỉ số âm đếm từ cuối: arr[-1] trả về phần tử cuối cùng. Ruby không ném ra lỗi đối với chỉ số vượt giới hạn, mà trả về nil.

### #8. Làm thế nào để tạo và thao tác với một Hash trong Ruby?
**Mức độ:** `Junior`

Một Hash trong Ruby liên kết các key với các value. Cú pháp hiện đại: { name: "Alice", age: 30 } dùng Symbol làm key. Cú pháp cổ điển: { :name => "Alice" } với rocket operator. Truy cập qua hash[:name]. Các key Symbol được ưa chuộng vì hiệu năng. Phương thức fetch() ném ra lỗi nếu key không tồn tại, khác với hash[:key] vốn trả về nil.

### #9. Sự khác biệt giữa if và unless trong Ruby là gì?
**Mức độ:** `Junior`

if thực thi khối lệnh nếu điều kiện là truthy, unless thực thi khối lệnh nếu điều kiện là falsy (tương đương if not). unless cải thiện khả năng đọc cho các điều kiện phủ định đơn giản. Không nên dùng unless với else vì nó làm code khó hiểu. Cả hai đều có thể dùng dạng postfix: puts "hello" if condition.

### #10. Câu lệnh case/when hoạt động như thế nào trong Ruby?
**Mức độ:** `Junior`

case/when trong Ruby so sánh một giá trị với nhiều trường hợp có thể bằng toán tử === (case equality). Khác với switch trong các ngôn ngữ khác, không có fall-through tự động và không cần break. else xử lý trường hợp mặc định. case/when có thể kiểm tra range (1..10), lớp (String), regex và hơn thế nữa.

### #11. Làm thế nào để định nghĩa một method với tham số mặc định trong Ruby?
**Mức độ:** `Junior`

Trong Ruby, tham số mặc định được định nghĩa bằng = trong chữ ký: def greet(name = "World"). Các tham số có giá trị mặc định phải được đặt sau các tham số bắt buộc. Có thể kết hợp tham số bắt buộc, tùy chọn, splat (*args) và keyword arguments trong cùng một method.

### #12. return ngầm định hoạt động như thế nào trong Ruby?
**Mức độ:** `Junior`

Trong Ruby, biểu thức được đánh giá cuối cùng của một method sẽ tự động được trả về mà không cần từ khóa return tường minh. Điều này làm cho code ngắn gọn và đúng phong cách hơn. return tường minh vẫn hữu ích cho việc trả về sớm (early return). Quy ước này cũng áp dụng cho blocks và lambdas.

### #13. block trong Ruby là gì và làm thế nào để truyền nó vào một method?
**Mức độ:** `Junior`

Block là một đoạn mã ẩn danh được truyền vào một method. Cú pháp: do...end cho block nhiều dòng, { } cho block một dòng. Block được thực thi thông qua yield trong method. Sự hiện diện của nó có thể kiểm tra bằng block_given?. Block không phải là một đối tượng trừ khi được chuyển thành Proc với &block.

### #14. Sự khác biệt giữa Proc và lambda trong Ruby là gì?
**Mức độ:** `Junior`

Proc và lambda là các đối tượng đại diện cho mã có thể thực thi, nhưng có những khác biệt quan trọng. lambda kiểm tra số lượng đối số (ArgumentError nếu sai), còn Proc thì không. Một return trong lambda sẽ trả về từ lambda, một return trong Proc sẽ trả về từ method bao quanh. lambda gần với các hàm truyền thống hơn.

### #15. Làm thế nào để sử dụng toán tử splat (*) trong Ruby?
**Mức độ:** `Junior`

Toán tử splat (*) có nhiều công dụng: trong định nghĩa method, nó thu thập một số lượng đối số thay đổi vào một Array (def method(*args)). Khi gọi, nó mở rộng một Array thành các đối số riêng lẻ. Double splat (**) làm điều tương tự cho keyword arguments với một Hash.

### #16. Phương thức each hoạt động như thế nào để lặp qua một collection trong Ruby?
**Mức độ:** `Junior`

each là phương thức lặp cơ bản trong Ruby. Nó duyệt qua từng phần tử của một collection và thực thi block được cung cấp. Nó trả về collection gốc, không phải kết quả của block. Đối với Hash, each truyền hai đối số vào block: khóa và giá trị. Đây là phương thức cơ sở của module Enumerable.

### #17. Sự khác biệt giữa map và each trong Ruby là gì?
**Mức độ:** `Junior`

each duyệt qua collection và thực thi block vì các tác dụng phụ, trả về collection gốc. map (bí danh collect) biến đổi từng phần tử thông qua block và trả về một Array mới chứa kết quả. Dùng map cho các phép biến đổi, each cho các tác dụng phụ như in ra hoặc thay đổi trạng thái bên ngoài.

### #18. Làm thế nào để sử dụng select và reject để lọc một collection trong Ruby?
**Mức độ:** `Junior`

select trả về một Array mới chỉ chứa các phần tử mà block trả về true. reject làm điều ngược lại: nó trả về các phần tử mà block trả về false. Các phương thức này không sửa đổi collection gốc. Các biến thể có ! (select!, reject!) sửa đổi tại chỗ.

### #19. Phương thức reduce (inject) hoạt động như thế nào trong Ruby?
**Mức độ:** `Junior`

reduce (bí danh inject) tích lũy một giá trị bằng cách lặp qua collection. Nó nhận một giá trị khởi tạo tùy chọn và một block với hai tham số: bộ tích lũy và phần tử hiện tại. Kết quả của block trở thành bộ tích lũy cho lần lặp tiếp theo. Không có giá trị khởi tạo, phần tử đầu tiên đóng vai trò bộ tích lũy.

### #20. Làm thế nào để sử dụng toán tử ba ngôi và các bộ điều chỉnh điều kiện trong Ruby?
**Mức độ:** `Junior`

Toán tử ba ngôi có cú pháp: condition ? value_if_true : value_if_false. Các bộ điều chỉnh điều kiện cho phép viết điều kiện ở dạng hậu tố: puts "hello" if condition hoặc return unless valid. Những hình thức này mang tính đặc trưng cho các biểu thức đơn giản và cải thiện khả năng đọc của mã Ruby.

### #21. Sự khác biệt giữa các toán tử && / || và and / or trong Ruby là gì?
**Mức độ:** `Junior`

Các toán tử && và || có độ ưu tiên cao (giống như trong C), trong khi and và or có độ ưu tiên rất thấp, thậm chí thấp hơn cả phép gán. Điều này có thể gây ra những lỗi tinh vi: x = false or true gán false cho x rồi mới đánh giá or. Nên dùng && và || cho điều kiện, dành and/or cho việc kiểm soát luồng.

### #22. Làm thế nào để sử dụng safe navigation operator (&.) trong Ruby?
**Mức độ:** `Junior`

Safe navigation operator (&.), còn được gọi là lonely operator, cho phép gọi một phương thức trên một đối tượng có thể là nil mà không phát sinh NoMethodError. Nếu đối tượng là nil, toàn bộ biểu thức trả về nil. Được giới thiệu trong Ruby 2.3, nó giúp tránh các chuỗi điều kiện như obj && obj.method. Hữu ích cho việc truy cập tùy chọn như user&.address&.city.

### #23. Làm thế nào để tạo và sử dụng một Range trong Ruby?
**Mức độ:** `Junior`

Một Range biểu diễn một khoảng giá trị. Cú pháp bao gồm: 1..5 bao gồm cả 1 và 5. Cú pháp loại trừ: 1...5 loại trừ 5. Range hoạt động với số, chữ cái ('a'..'z') và bất kỳ đối tượng nào triển khai <=> và succ. Được dùng trong các điều kiện case/when, vòng lặp và để trích xuất chuỗi con hoặc mảng con.

### #24. Làm thế nào để chuyển đổi String thành Symbol và ngược lại trong Ruby?
**Mức độ:** `Junior`

Để chuyển đổi String thành Symbol, hãy dùng to_sym hoặc intern: "name".to_sym trả về :name. Để làm ngược lại, hãy dùng to_s: :name.to_s trả về "name". Những phép chuyển đổi này phổ biến khi làm việc với Hash, nơi các key có thể là String (JSON) hoặc Symbol (code Ruby nội bộ).

### #25. Làm thế nào để sử dụng keyword arguments trong Ruby?
**Mức độ:** `Junior`

Keyword arguments cho phép đặt tên cho các tham số khi gọi: def greet(name:, age: 18). Gọi với greet(name: "Alice", age: 25). Các tham số có giá trị mặc định là tùy chọn. Ruby 3.0 đã tách keyword arguments khỏi các Hash vị trí để tránh sự mơ hồ. Dùng **kwargs để bắt tất cả các keyword arguments.
