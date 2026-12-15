# 02. Cấu trúc dữ liệu Go

- **Công nghệ:** Go (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Go](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#26** (`Junior`) — Slice trong Go là gì?
- **#27** (`Junior`) — Sự khác biệt chính giữa array và slice trong Go là gì?
- **#28** (`Junior`) — Làm thế nào để tạo một slice rỗng trong Go?
- **#29** (`Junior`) — Nên dùng hàm nào để khởi tạo một slice với dung lượng cụ thể?
- **#30** (`Junior`) — Điều gì xảy ra khi thêm một phần tử vào slice đã đạt đến dung lượng tối đa?
- **#31** (`Junior`) — Làm thế nào để truy cập phần tử cuối cùng của một slice không rỗng?
- **#32** (`Junior`) — Map trong Go là gì?
- **#33** (`Junior`) — Làm thế nào để tạo một map đã được khởi tạo trong Go?
- **#34** (`Junior`) — Làm thế nào để kiểm tra một khóa có tồn tại trong map hay không?
- **#35** (`Junior`) — Struct trong Go là gì?
- **#36** (`Junior`) — Làm thế nào để khởi tạo một struct với các giá trị cụ thể?
- **#37** (`Junior`) — Một trường của struct bắt đầu bằng chữ in hoa có ý nghĩa gì?
- **#38** (`Junior`) — Pointer trong Go là gì?
- **#39** (`Junior`) — Làm thế nào để lấy một pointer tới một biến đã tồn tại?
- **#40** (`Junior`) — Tại sao truyền một pointer struct làm tham số hàm?
- **#41** (`Junior`) — Việc dereference một pointer nil trả về điều gì?
- **#42** (`Junior`) — Sự khác biệt giữa make và new trong Go là gì?
- **#43** (`Junior`) — Khi nào nên dùng make so với new trong Go?
- **#44** (`Junior`) — Giá trị nil đại diện cho điều gì trong Go?
- **#45** (`Junior`) — Có thể thêm phần tử vào một slice nil bằng append không?

---

## Câu hỏi & Câu trả lời nhanh

### #26. Slice trong Go là gì?
**Mức độ:** `Junior`

Slice là một khung nhìn động trên một array nền tảng, cho phép thao tác với các chuỗi phần tử có độ dài thay đổi. Khác với array vốn có kích thước cố định được xác định lúc biên dịch, slice có thể tăng hoặc giảm động thông qua các thao tác như append. Sự linh hoạt này khiến nó trở thành cấu trúc dữ liệu tuần tự được dùng phổ biến nhất trong Go để lưu trữ các tập hợp phần tử đồng nhất.

### #27. Sự khác biệt chính giữa array và slice trong Go là gì?
**Mức độ:** `Junior`

Sự khác biệt cơ bản nằm ở kích thước: array có kích thước cố định được xác định lúc biên dịch và là một phần của chính kiểu dữ liệu, trong khi slice có kích thước động có thể thay đổi lúc chạy. Sự khác biệt này nghĩa là hai array có kích thước khác nhau được coi là các kiểu không tương thích, trong khi mọi slice cùng kiểu phần tử đều tương thích. Do đó slice linh hoạt hơn và được dùng phổ biến hơn trong mã Go hiện đại.

### #28. Làm thế nào để tạo một slice rỗng trong Go?
**Mức độ:** `Junior`

Cú pháp literal với cặp ngoặc vuông rỗng theo sau là cặp ngoặc nhọn rỗng là cách thành ngữ để tạo một slice rỗng đã được khởi tạo. Cách này tạo ra một slice có độ dài 0 nhưng không nil, sẵn sàng nhận phần tử qua append. Khác với một khai báo đơn giản tạo ra slice nil, việc khởi tạo tường minh này đảm bảo một slice dùng được ngay mà không có nguy cơ hành vi bất ngờ khi thêm phần tử.

### #29. Nên dùng hàm nào để khởi tạo một slice với dung lượng cụ thể?
**Mức độ:** `Junior`

Hàm dựng sẵn make cho phép tạo một slice bằng cách chỉ định độ dài ban đầu và tùy chọn dung lượng của nó. Cấp phát trước dung lượng bằng make tránh được việc tái cấp phát liên tiếp khi thêm phần tử sau này qua append, giúp cải thiện đáng kể hiệu năng cho các tập hợp có kích thước cuối cùng đã biết gần đúng. Cú pháp đầy đủ là make với kiểu, độ dài và dung lượng làm đối số.

### #30. Điều gì xảy ra khi thêm một phần tử vào slice đã đạt đến dung lượng tối đa?
**Mức độ:** `Junior`

Khi đạt đến dung lượng, Go tự động cấp phát một array nền tảng mới với dung lượng thường được nhân đôi, sao chép tất cả các phần tử hiện có vào array mới này, rồi thêm phần tử mới. Việc tái cấp phát này là một thao tác tốn kém về mặt hiệu năng, đó là lý do nên cấp phát trước dung lượng bằng make khi đã biết trước kích thước gần đúng.

### #31. Làm thế nào để truy cập phần tử cuối cùng của một slice không rỗng?
**Mức độ:** `Junior`

Cú pháp dùng chỉ số được tính bằng cách lấy độ dài của slice (qua len) trừ đi 1. Cách này là cần thiết vì chỉ số trong Go bắt đầu từ 0, nên phần tử cuối cùng luôn ở vị trí độ dài trừ một. Cần kiểm tra slice không rỗng trước khi dùng cú pháp này để tránh chỉ số vượt giới hạn gây ra panic lúc chạy.

### #32. Map trong Go là gì?
**Mức độ:** `Junior`

Map là một cấu trúc dữ liệu không có thứ tự, liên kết các khóa duy nhất với các giá trị, được hiện thực dưới dạng bảng băm. Map cho phép các thao tác chèn, tra cứu và xóa trong thời gian hằng số trung bình. Kiểu khóa phải so sánh được bằng toán tử bằng, do đó loại trừ slice, map và hàm làm khóa.

### #33. Làm thế nào để tạo một map đã được khởi tạo trong Go?
**Mức độ:** `Junior`

Hàm make là cách tiêu chuẩn để tạo một map sẵn sàng sử dụng bằng cách chỉ định kiểu khóa và kiểu giá trị. Một map được tạo bằng make là không nil và có thể nhận các phép chèn ngay lập tức mà không có nguy cơ panic. Cũng có thể cấp phát trước một dung lượng ước tính làm đối số thứ hai tùy chọn để tối ưu hiệu năng khi đã biết số lượng phần tử gần đúng.

### #34. Làm thế nào để kiểm tra một khóa có tồn tại trong map hay không?
**Mức độ:** `Junior`

Idiom chuẩn trong Go dùng phép gán hai giá trị, trong đó giá trị đầu là giá trị tương ứng với khóa và giá trị thứ hai là một boolean cho biết sự hiện diện của khóa. Cú pháp này tránh nhầm lẫn giữa một khóa không tồn tại và một khóa tồn tại với giá trị zero của kiểu. Kiểm tra sự tồn tại trước khi dùng một giá trị là cách làm được khuyến nghị để tránh các lỗi tinh vi.

### #35. Struct trong Go là gì?
**Mức độ:** `Junior`

Struct là một kiểu hợp thành cho phép nhóm nhiều trường có tên với các kiểu có thể khác nhau dưới một thực thể duy nhất. Struct là cách chính trong Go để tạo các kiểu tùy chỉnh phức tạp và mô hình hóa các đối tượng nghiệp vụ. Khác với lớp trong các ngôn ngữ hướng đối tượng, struct của Go không có kế thừa nhưng có thể nhúng các struct khác để tạo thành các kiểu phong phú hơn.

### #36. Làm thế nào để khởi tạo một struct với các giá trị cụ thể?
**Mức độ:** `Junior`

Cú pháp literal với dấu ngoặc nhọn cho phép khởi tạo một struct bằng cách đặt tên rõ ràng cho từng trường và giá trị tương ứng. Cách này được ưa chuộng hơn vì nó làm cho mã tự tài liệu hóa và bền vững trước những thay đổi về thứ tự các trường trong định nghĩa struct. Các trường không được nêu sẽ tự động nhận giá trị zero, đảm bảo rằng mọi struct luôn ở trạng thái hợp lệ sau khi khởi tạo.

### #37. Một trường của struct bắt đầu bằng chữ in hoa có ý nghĩa gì?
**Mức độ:** `Junior`

Trong Go, chữ hoa hay chữ thường của ký tự đầu tiên của một định danh quyết định khả năng truy cập của nó: chữ in hoa làm cho trường được xuất (exported) và truy cập được từ các gói khác, trong khi chữ thường làm cho nó riêng tư đối với gói hiện tại. Quy tắc này áp dụng đồng nhất cho các trường struct, hàm, kiểu và hằng. Việc xuất tường minh thông qua kiểu viết hoa tránh được nhu cầu về các từ khóa như public hay private và làm cho khả năng truy cập hiển hiện ngay khi đọc mã.

### #38. Pointer trong Go là gì?
**Mức độ:** `Junior`

Pointer là một biến chứa địa chỉ bộ nhớ của một biến khác thay vì giá trị trực tiếp của nó. Pointer cho phép chia sẻ và sửa đổi dữ liệu mà không sao chép toàn bộ, điều này thiết yếu cho hiệu quả với các cấu trúc lớn và để hiện thực các thay đổi trong hàm. Toán tử ampersand lấy địa chỉ của một biến và dấu sao dereference một pointer để truy cập giá trị được trỏ tới.

### #39. Làm thế nào để lấy một pointer tới một biến đã tồn tại?
**Mức độ:** `Junior`

Toán tử ampersand đặt trước một biến sẽ trả về địa chỉ bộ nhớ của nó, qua đó tạo ra một pointer tới biến đó. Thao tác này được gọi là lấy địa chỉ và là nền tảng để truyền đối số theo tham chiếu vào các hàm. Kiểu của pointer kết quả bao gồm dấu sao trước kiểu cơ sở, cho biết đó là một pointer chứ không phải giá trị chính nó.

### #40. Tại sao truyền một pointer struct làm tham số hàm?
**Mức độ:** `Junior`

Truyền một pointer tránh việc sao chép toàn bộ struct khi gọi hàm và cho phép hàm sửa đổi trực tiếp struct gốc. Với các cấu trúc lớn, cách này cải thiện đáng kể hiệu năng bằng cách tránh các thao tác sao chép bộ nhớ tốn kém. Hơn nữa, đó là cách duy nhất để hiện thực các phương thức sửa đổi receiver của chúng, một mẫu thiết yếu trong Go cho các kiểu có thể thay đổi.

### #41. Việc dereference một pointer nil trả về điều gì?
**Mức độ:** `Junior`

Dereference một pointer nil gây ra panic lúc chạy, làm dừng chương trình nếu không được phục hồi qua recover. Tình huống này là một trong những lỗi phổ biến nhất trong Go và phải được tránh bằng cách kiểm tra một cách có hệ thống rằng một pointer không phải nil trước khi dereference nó. Các thực hành tốt khuyến nghị trả về lỗi tường minh thay vì mạo hiểm với các pointer nil chưa được kiểm tra.

### #42. Sự khác biệt giữa make và new trong Go là gì?
**Mức độ:** `Junior`

Hàm make khởi tạo và trả về một giá trị kiểu slice, map hoặc channel sẵn sàng sử dụng, trong khi new cấp phát bộ nhớ được đặt về 0 và trả về một pointer tới bất kỳ kiểu nào. make đặc thù cho các kiểu tham chiếu cần khởi tạo phức tạp, còn new mang tính tổng quát nhưng chỉ thực hiện cấp phát đơn giản. Đối với slice và map, luôn phải dùng make vì new sẽ tạo ra một pointer tới một giá trị nil không dùng được.

### #43. Khi nào nên dùng make so với new trong Go?
**Mức độ:** `Junior`

Dùng make độc quyền để tạo slice, map và channel vì các kiểu này cần khởi tạo các cấu trúc nội bộ của chúng để dùng được. Dùng new khi cần một pointer tới một giá trị được đặt về 0 của bất kỳ kiểu nào, thường cho các struct mà ta muốn tránh sao chép. Trong thực tế, make phổ biến hơn nhiều vì các kiểu tham chiếu hiện diện khắp nơi trong Go idiomatic.

### #44. Giá trị nil đại diện cho điều gì trong Go?
**Mức độ:** `Junior`

Nil là giá trị zero cho pointer, slice, map, channel, hàm và interface, đại diện cho sự vắng mặt của một giá trị hoặc tham chiếu đã được khởi tạo. Khác với null trong các ngôn ngữ khác, nil trong Go có kiểu và mỗi kiểu có nil riêng của mình. Kiểm tra một giá trị tham chiếu không phải nil trước khi dùng là một thực hành phòng thủ thiết yếu để tránh panic lúc chạy.

### #45. Có thể thêm phần tử vào một slice nil bằng append không?
**Mức độ:** `Junior`

Có, append hoạt động chính xác trên một slice nil bằng cách tự động khởi tạo nó trong lần thêm phần tử đầu tiên. Đặc tính này khiến các slice nil rất tiện lợi vì chúng có thể được dùng trực tiếp mà không cần khởi tạo tường minh trước. Tuy nhiên, điều quan trọng là phải gán lại kết quả của append vì hàm có thể trả về một slice mới nếu cần tái cấp phát.
