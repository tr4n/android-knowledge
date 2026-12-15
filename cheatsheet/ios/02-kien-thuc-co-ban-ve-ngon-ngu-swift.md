# 02. Kiến thức cơ bản về ngôn ngữ Swift

- **Công nghệ:** iOS (Mobile)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 15 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục iOS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Array trong Swift là gì?
- **#27** (`Junior`) — Điều gì đặc trưng cho một Set trong Swift?
- **#28** (`Junior`) — Dictionary trong Swift là gì?
- **#29** (`Junior`) — Thuộc tính lưu trữ (stored property) trong Swift là gì?
- **#30** (`Junior`) — Thuộc tính tính toán (computed property) trong Swift là gì?
- **#31** (`Junior`) — Thuộc tính lazy trong Swift là gì?
- **#32** (`Junior`) — Khi nào nên dùng Dictionary thay vì Array?
- **#33** (`Junior`) — Generic trong Swift là gì?
- **#34** (`Junior`) — Lợi thế của quyền truy cập private so với public là gì?
- **#35** (`Junior`) — Toán tử as? làm gì trong type casting?
- **#36** (`Junior`) — Toán tử is được dùng để làm gì trong kiểm tra kiểu?
- **#37** (`Junior`) — Sự khác biệt giữa as và as! trong ép kiểu là gì?
- **#38** (`Junior`) — Property observer trong Swift là gì?
- **#39** (`Junior`) — Generic constraint trong Swift là gì?
- **#40** (`Junior`) — Khi nào dùng willSet và didSet trong observer?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Array trong Swift là gì?
**Mức độ:** `Junior`

Array là một collection có thứ tự lưu trữ các phần tử cùng kiểu và cho phép trùng lặp. Các phần tử có thể truy cập bằng chỉ số bắt đầu từ 0. Array duy trì thứ tự chèn và phù hợp khi thứ tự các phần tử quan trọng.

### #27. Điều gì đặc trưng cho một Set trong Swift?
**Mức độ:** `Junior`

Set là một collection không có thứ tự gồm các phần tử duy nhất. Mỗi phần tử chỉ xuất hiện một lần. Set tối ưu cho việc kiểm tra thành viên nhanh và đảm bảo tính duy nhất. Khác với Array, thứ tự chèn không được giữ lại.

### #28. Dictionary trong Swift là gì?
**Mức độ:** `Junior`

Dictionary là một collection không có thứ tự gồm các cặp khóa-giá trị. Mỗi khóa là duy nhất và cho phép truy cập nhanh đến giá trị liên kết của nó. Dictionary phù hợp để lưu trữ dữ liệu liên quan được xác định bằng khóa, như một danh bạ điện thoại nơi tên là khóa. Truy cập theo khóa có thời gian hằng số O(1).

### #29. Thuộc tính lưu trữ (stored property) trong Swift là gì?
**Mức độ:** `Junior`

Thuộc tính lưu trữ giữ một giá trị trong bộ nhớ cho mỗi instance. Nó được khai báo bằng var hoặc let và chiếm không gian bộ nhớ. Thuộc tính lưu trữ là phổ biến nhất và bảo toàn trạng thái của instance.

### #30. Thuộc tính tính toán (computed property) trong Swift là gì?
**Mức độ:** `Junior`

Thuộc tính tính toán tính giá trị của nó mỗi lần truy cập mà không lưu trữ giá trị trực tiếp. Nó có một getter và tùy chọn một setter. Thuộc tính tính toán đóng gói logic và tạo ra các thuộc tính dẫn xuất từ các thuộc tính khác. Chúng hữu ích để duy trì tính nhất quán của dữ liệu.

### #31. Thuộc tính lazy trong Swift là gì?
**Mức độ:** `Junior`

Thuộc tính lazy chỉ khởi tạo giá trị của nó ở lần truy cập đầu tiên, không phải khi tạo instance. Điều này tối ưu bộ nhớ và cải thiện hiệu năng cho các thuộc tính tốn kém hiếm khi dùng. Thuộc tính lazy phải được khai báo bằng var vì giá trị của nó thay đổi sau khi khởi tạo. Hữu ích để tải các tài nguyên nặng theo yêu cầu.

### #32. Khi nào nên dùng Dictionary thay vì Array?
**Mức độ:** `Junior`

Dùng Dictionary khi dữ liệu được liên kết với các khóa định danh và truy cập theo khóa tự nhiên hơn truy cập theo chỉ số. Ví dụ, lưu thông tin người dùng cùng với định danh duy nhất của họ. Dictionary cung cấp tra cứu O(1) theo khóa. Array phù hợp khi thứ tự quan trọng hoặc truy cập tuần tự là đủ.

### #33. Generic trong Swift là gì?
**Mức độ:** `Junior`

Generic cho phép viết mã linh hoạt và tái sử dụng được, hoạt động với bất kỳ kiểu nào. Ví dụ, một hàm generic có thể nhận Array of String hoặc Array of Int mà không trùng lặp mã. Generic tăng tính linh hoạt trong khi vẫn giữ an toàn kiểu tại thời điểm biên dịch.

### #34. Lợi thế của quyền truy cập private so với public là gì?
**Mức độ:** `Junior`

private giới hạn quyền truy cập vào một thuộc tính chỉ trong file chứa khai báo của nó, đóng gói các chi tiết bên trong. public cho phép truy cập từ bất kỳ đâu trong module hoặc project. Dùng private bảo vệ phần triển khai bên trong, giảm sự phụ thuộc giữa các thành phần và tạo điều kiện cho các thay đổi trong tương lai mà không phá vỡ API công khai.

### #35. Toán tử as? làm gì trong type casting?
**Mức độ:** `Junior`

as? thực hiện ép kiểu optional, trả về nil nếu ép kiểu thất bại, thay vì gây ra lỗi nghiêm trọng. Nó phù hợp với các phép ép kiểu có thể không hợp lệ mà không thể đảm bảo thành công. Dùng as? với if let hoặc guard let giúp bảo vệ khỏi các phép ép kiểu bất khả thi và tránh crash khi chạy.

### #36. Toán tử is được dùng để làm gì trong kiểm tra kiểu?
**Mức độ:** `Junior`

is kiểm tra xem một instance có thuộc về một kiểu cụ thể hay không và trả về giá trị boolean true hoặc false. Nó khác với ép kiểu, vốn thực sự chuyển đổi kiểu. Dùng is trước as cho phép xác minh phép ép kiểu có an toàn không trước khi thực hiện, nhưng trên thực tế as? thường mang tính idiomatic hơn để kết hợp kiểm tra và chuyển đổi.

### #37. Sự khác biệt giữa as và as! trong ép kiểu là gì?
**Mức độ:** `Junior`

as thực hiện ép kiểu an toàn được trình biên dịch đảm bảo (upcasting lên kiểu cha), trong khi as! ép kiểu cưỡng bức và gây ra lỗi nghiêm trọng nếu thất bại khi chạy. Chỉ dùng as! khi hoàn toàn chắc chắn về kiểu cơ sở, nếu không hãy dùng as? để tránh crash và xử lý lỗi một cách mượt mà.

### #38. Property observer trong Swift là gì?
**Mức độ:** `Junior`

Property observer thực thi mã trước hoặc sau khi thuộc tính lưu trữ bị thay đổi. willSet thực thi ngay trước khi thay đổi với quyền truy cập giá trị mới, didSet ngay sau đó với quyền truy cập giá trị cũ. Observer cho phép kích hoạt các hành động liên quan đến thay đổi, chẳng hạn cập nhật giao diện người dùng hoặc kiểm tra dữ liệu.

### #39. Generic constraint trong Swift là gì?
**Mức độ:** `Junior`

Generic constraint giới hạn các kiểu được tham số generic chấp nhận bằng cách yêu cầu tuân thủ một protocol hoặc kế thừa một lớp. Ví dụ, ràng buộc T là Equatable cho phép so sánh các phần tử bằng ==. Các ràng buộc đảm bảo generic chỉ chấp nhận các kiểu có khả năng cần thiết, bảo đảm an toàn tại thời điểm biên dịch.

### #40. Khi nào dùng willSet và didSet trong observer?
**Mức độ:** `Junior`

willSet thực thi ngay trước khi thay đổi, cho phép truy cập giá trị mới qua newValue, trong khi didSet thực thi ngay sau đó với quyền truy cập giá trị cũ qua oldValue. Dùng willSet để chuẩn bị thay đổi hoặc kiểm tra, didSet để phản ứng với thay đổi. Ví dụ, didSet có thể cập nhật giao diện người dùng sau khi thuộc tính bị thay đổi.
