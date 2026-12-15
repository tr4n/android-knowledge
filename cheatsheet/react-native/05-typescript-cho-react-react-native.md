# 05. TypeScript cho React & React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#88** (`Junior`) — Lợi ích chính của việc sử dụng TypeScript trong một dự án React Native là gì?
- **#89** (`Junior`) — Sự khác biệt giữa type và interface trong TypeScript là gì?
- **#90** (`Junior`) — Làm thế nào để định kiểu đúng cho props của một component hàm React Native?
- **#91** (`Junior`) — Làm thế nào để định kiểu hook useState với một kiểu tùy chỉnh trong TypeScript?
- **#92** (`Junior`) — Kiểu generic trong TypeScript là gì và nó được dùng để làm gì?
- **#93** (`Junior`) — Làm thế nào để định kiểu đúng cho useRef khi tham chiếu đến một component TextInput?
- **#94** (`Junior`) — Discriminated union trong TypeScript là gì?
- **#95** (`Junior`) — Làm thế nào để định kiểu các tham số điều hướng với React Navigation trong TypeScript?
- **#96** (`Junior`) — Utility type nào của TypeScript làm cho tất cả các thuộc tính của một kiểu trở thành tùy chọn?
- **#97** (`Junior`) — Làm thế nào để định kiểu một phản hồi API với dữ liệu có thể bị thiếu trong TypeScript?
- **#98** (`Junior`) — Utility type nào cho phép trích xuất một tập con các thuộc tính từ một kiểu hiện có?
- **#99** (`Junior`) — Làm thế nào để định kiểu đúng cho callback onPress của một component TouchableOpacity?
- **#100** (`Junior`) — Utility type nào cho phép loại trừ một số thuộc tính nhất định khỏi một kiểu hiện có?
- **#101** (`Junior`) — Làm thế nào để tạo một hook tùy chỉnh có định kiểu trả về nhiều giá trị trong TypeScript?
- **#102** (`Junior`) — Type guard trong TypeScript là gì và sử dụng nó như thế nào?
- **#103** (`Junior`) — Làm thế nào để định kiểu đúng cho props children của một component React Native?
- **#104** (`Junior`) — Utility type nào làm cho tất cả các thuộc tính của một kiểu trở thành bắt buộc?
- **#105** (`Junior`) — Làm thế nào để định kiểu hook useRoute của React Navigation để lấy các tham số màn hình?
- **#106** (`Junior`) — Làm thế nào để định kiểu một component chấp nhận tất cả props của một View native cộng với các props tùy chỉnh?
- **#107** (`Junior`) — Làm thế nào để định kiểu một hàm bất đồng bộ có thể thất bại với các loại lỗi khác nhau?
- **#108** (`Junior`) — Làm thế nào để trích xuất kiểu props từ một component React hiện có trong TypeScript?
- **#109** (`Junior`) — Sự khác biệt giữa never và void với vai trò kiểu trả về trong TypeScript là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #88. Lợi ích chính của việc sử dụng TypeScript trong một dự án React Native là gì?
**Mức độ:** `Junior`

TypeScript phát hiện các lỗi kiểu tại thời điểm biên dịch, trước cả khi ứng dụng chạy. Điều này giảm đáng kể các lỗi trong môi trường production liên quan đến kiểu không chính xác, cải thiện tính năng tự động hoàn thành trong IDE và làm cho mã tự tài liệu hóa hơn. Trong một dự án React Native, điều này đặc biệt giúp định kiểu đúng cho props, state và phản hồi API.

### #89. Sự khác biệt giữa type và interface trong TypeScript là gì?
**Mức độ:** `Junior`

Interface có thể được mở rộng và hợp nhất thông qua declaration merging, điều này hữu ích để mở rộng các kiểu của thư viện bên thứ ba. Type linh hoạt hơn và có thể biểu diễn union, intersection và các kiểu nguyên thủy. Trong thực tế, đối với các đối tượng đơn giản thì cả hai có thể thay thế cho nhau, nhưng interface được ưu tiên cho props của component React vì chúng cho phép mở rộng.

### #90. Làm thế nào để định kiểu đúng cho props của một component hàm React Native?
**Mức độ:** `Junior`

Phương pháp được khuyến nghị là định nghĩa một interface cho props và sử dụng nó như một kiểu generic hoặc chú thích tham số. Bạn có thể dùng React.FC với generic, hoặc định kiểu trực tiếp cho props trong chữ ký hàm. Cách thứ hai thường được ưa chuộng hơn vì React.FC ngầm bao gồm children, điều có thể không mong muốn.

### #91. Làm thế nào để định kiểu hook useState với một kiểu tùy chỉnh trong TypeScript?
**Mức độ:** `Junior`

Để định kiểu useState với một kiểu tùy chỉnh, bạn cần truyền kiểu đó dưới dạng generic trong dấu ngoặc nhọn. TypeScript có thể suy ra kiểu từ giá trị ban đầu đối với các kiểu nguyên thủy, nhưng đối với các đối tượng phức tạp hoặc union thì nên chỉ định kiểu một cách rõ ràng. Cách này đảm bảo rằng setter chỉ chấp nhận các giá trị đúng kiểu.

### #92. Kiểu generic trong TypeScript là gì và nó được dùng để làm gì?
**Mức độ:** `Junior`

Generic cho phép tạo ra các component hoặc hàm có thể tái sử dụng, hoạt động với nhiều kiểu khác nhau trong khi vẫn duy trì tính an toàn kiểu. Thay vì định nghĩa một kiểu cố định hoặc dùng any, bạn định nghĩa một tham số kiểu sẽ được chỉ định khi sử dụng. Điều này đặc biệt hữu ích cho các hàm tiện ích, component danh sách hoặc hook tùy chỉnh.

### #93. Làm thế nào để định kiểu đúng cho useRef khi tham chiếu đến một component TextInput?
**Mức độ:** `Junior`

Để định kiểu useRef với một phần tử React Native như TextInput, bạn cần truyền kiểu của phần tử dưới dạng generic và khởi tạo với null. Kiểu được trả về sẽ là RefObject chứa current, có thể là null hoặc kiểu được chỉ định. Cách này cho phép truy cập các phương thức của component như focus() với tính an toàn kiểu đầy đủ.

### #94. Discriminated union trong TypeScript là gì?
**Mức độ:** `Junior`

Discriminated union là một union của các kiểu chia sẻ một thuộc tính chung (bộ phân biệt) cho phép TypeScript phân biệt giữa các biến thể. Ví dụ, một kiểu Status với các biến thể loading, success và error, mỗi biến thể được xác định bằng thuộc tính status. Điều này rất hữu ích để mô hình hóa các trạng thái của một yêu cầu API hoặc các action Redux.

### #95. Làm thế nào để định kiểu các tham số điều hướng với React Navigation trong TypeScript?
**Mức độ:** `Junior`

React Navigation sử dụng một kiểu RootStackParamList định nghĩa các tham số mong đợi cho mỗi màn hình. Kiểu này sau đó được dùng với NativeStackScreenProps hoặc các hook useNavigation và useRoute để có được tính an toàn kiểu cho các tham số. Mỗi màn hình có thể có một kiểu tham số cụ thể hoặc undefined nếu không cần tham số nào.

### #96. Utility type nào của TypeScript làm cho tất cả các thuộc tính của một kiểu trở thành tùy chọn?
**Mức độ:** `Junior`

Partial nhận một kiểu và trả về một kiểu mới trong đó tất cả các thuộc tính đều là tùy chọn. Điều này rất hữu ích cho các cập nhật state một phần hoặc props mặc định trong React Native. Ví dụ, Partial<User> cho phép truyền chỉ một số thuộc tính nhất định trong khi cập nhật mà không phải cung cấp tất cả các thuộc tính bắt buộc.

### #97. Làm thế nào để định kiểu một phản hồi API với dữ liệu có thể bị thiếu trong TypeScript?
**Mức độ:** `Junior`

Đối với phản hồi API, nên sử dụng các thuộc tính tùy chọn hoặc union với null/undefined cho các trường có thể bị thiếu. Bạn cũng có thể dùng một discriminated union để biểu diễn các trạng thái loading, success và error. Cách này buộc phải xử lý tất cả các trường hợp có thể trong mã, tránh các lỗi thời gian chạy.

### #98. Utility type nào cho phép trích xuất một tập con các thuộc tính từ một kiểu hiện có?
**Mức độ:** `Junior`

Pick cho phép chọn một số thuộc tính từ một kiểu để tạo ra một kiểu mới. Điều này rất hữu ích khi bạn chỉ muốn truyền một số trường nhất định của một đối tượng cho một component hoặc hàm. Ví dụ, Pick<User, 'id' | 'name'> tạo một kiểu chỉ với các thuộc tính id và name từ User.

### #99. Làm thế nào để định kiểu đúng cho callback onPress của một component TouchableOpacity?
**Mức độ:** `Junior`

Callback onPress của TouchableOpacity nhận một GestureResponderEvent làm tham số và không trả về gì (void). Bạn có thể định kiểu hàm như một arrow function chấp nhận sự kiện này hoặc đơn giản dùng một hàm không tham số nếu sự kiện không được sử dụng. Kiểu chính xác có sẵn từ react-native.

### #100. Utility type nào cho phép loại trừ một số thuộc tính nhất định khỏi một kiểu hiện có?
**Mức độ:** `Junior`

Omit là nghịch đảo của Pick: nó tạo một kiểu mới bằng cách loại trừ các thuộc tính được chỉ định. Điều này hữu ích để tạo các biến thể kiểu không có một số thuộc tính nhất định. Ví dụ, Omit<User, 'password'> tạo một kiểu User không có thuộc tính password, lý tưởng cho dữ liệu gửi đến client.

### #101. Làm thế nào để tạo một hook tùy chỉnh có định kiểu trả về nhiều giá trị trong TypeScript?
**Mức độ:** `Junior`

Đối với một hook tùy chỉnh trả về nhiều giá trị, TypeScript tự động suy ra một tuple nếu sử dụng as const hoặc nếu định nghĩa rõ ràng kiểu trả về. Cách phổ biến nhất là trả về một mảng được định kiểu như tuple hoặc một đối tượng. Việc định nghĩa rõ ràng kiểu trả về cải thiện API và tài liệu của hook.

### #102. Type guard trong TypeScript là gì và sử dụng nó như thế nào?
**Mức độ:** `Junior`

Type guard là một hàm thực hiện kiểm tra ở thời điểm chạy và có kiểu trả về là một vị từ kiểu (tham số is Type). Điều này cho phép TypeScript thu hẹp kiểu của một biến trong khối điều kiện. Nó đặc biệt hữu ích để xác thực dữ liệu API hoặc phân biệt các thành viên của một union.

### #103. Làm thế nào để định kiểu đúng cho props children của một component React Native?
**Mức độ:** `Junior`

Để định kiểu children, người ta thường dùng React.ReactNode, chấp nhận tất cả các kiểu hợp lệ làm children: các phần tử JSX, chuỗi, số, null, undefined, mảng hoặc fragment. PropsWithChildren là một utility type tự động thêm children?: ReactNode vào các props hiện có. Nó linh hoạt hơn ReactElement vốn chỉ chấp nhận các phần tử JSX.

### #104. Utility type nào làm cho tất cả các thuộc tính của một kiểu trở thành bắt buộc?
**Mức độ:** `Junior`

Required là nghịch đảo của Partial: nó chuyển tất cả các thuộc tính tùy chọn thành các thuộc tính bắt buộc. Điều này hữu ích khi bạn có một kiểu với các thuộc tính tùy chọn nhưng muốn đảm bảo tất cả đều có mặt trong một ngữ cảnh cụ thể, như sau khi xác thực hoặc hydrat hóa dữ liệu hoàn chỉnh.

### #105. Làm thế nào để định kiểu hook useRoute của React Navigation để lấy các tham số màn hình?
**Mức độ:** `Junior`

Hook useRoute có thể được định kiểu với RouteProp và kiểu ParamList tương ứng. Bạn chỉ định kiểu tham số của màn hình hiện tại để có được tính năng tự động hoàn thành và kiểm tra kiểu trên route.params. Điều này ngăn ngừa lỗi khi truy cập các tham số không tồn tại hoặc bị định kiểu sai.

### #106. Làm thế nào để định kiểu một component chấp nhận tất cả props của một View native cộng với các props tùy chỉnh?
**Mức độ:** `Junior`

Bạn sử dụng phép giao kiểu (intersection) với ViewProps từ react-native và các props tùy chỉnh. ComponentProps hoặc ViewProps cho phép lấy tất cả các props từ component native. Kỹ thuật này rất cần thiết để tạo các component wrapper mở rộng chức năng của component native trong khi vẫn giữ định kiểu đầy đủ của chúng.

### #107. Làm thế nào để định kiểu một hàm bất đồng bộ có thể thất bại với các loại lỗi khác nhau?
**Mức độ:** `Junior`

Cách tốt nhất là sử dụng kiểu Result hoặc Either biểu diễn rõ ràng thành công hoặc thất bại. Bạn có thể dùng một discriminated union với một trường success hoặc error. Cách này buộc phải xử lý tất cả các trường hợp lỗi và tránh các try-catch chung chung. Điều này đặc biệt hữu ích cho các lệnh gọi API.

### #108. Làm thế nào để trích xuất kiểu props từ một component React hiện có trong TypeScript?
**Mức độ:** `Junior`

React.ComponentProps cho phép trích xuất kiểu props từ bất kỳ component React nào, dù là hàm hay dựa trên lớp. Điều này đặc biệt hữu ích để tạo các component wrapper hoặc tái sử dụng định kiểu từ một component bên thứ ba. Bạn cũng có thể dùng ComponentPropsWithoutRef để loại trừ prop ref.

### #109. Sự khác biệt giữa never và void với vai trò kiểu trả về trong TypeScript là gì?
**Mức độ:** `Junior`

void cho biết một hàm không trả về giá trị hữu ích (có thể trả về undefined một cách ngầm định). never cho biết một hàm không bao giờ trả về một cách bình thường: nó luôn ném ra một ngoại lệ hoặc lặp vô hạn. never hữu ích cho các hàm xử lý lỗi hoặc các khẳng định toàn diện trong câu lệnh switch.
