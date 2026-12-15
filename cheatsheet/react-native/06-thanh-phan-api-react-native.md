# 06. Thành phần & API React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#110** (`Junior`) — Nên sử dụng thành phần nào để tạo một nút đơn giản với hiệu ứng trong suốt khi chạm?
- **#111** (`Junior`) — Prop nào của TextInput cho phép ẩn văn bản đã nhập, hữu ích cho các trường mật khẩu?
- **#112** (`Junior`) — Làm thế nào để lấy giá trị đã nhập trong TextInput theo cách được kiểm soát?
- **#113** (`Junior`) — Sự khác biệt chính giữa TouchableOpacity và Pressable là gì?
- **#114** (`Junior`) — Làm thế nào để hiển thị một chỉ báo tải được căn giữa màn hình?
- **#115** (`Junior`) — Làm thế nào để kiểm tra xem ứng dụng đang chạy trên iOS hay Android?
- **#116** (`Junior`) — Prop nào của Modal cho phép hiển thị nền bán trong suốt?
- **#117** (`Junior`) — Làm thế nào để lấy kích thước màn hình của thiết bị?
- **#118** (`Junior`) — Nên sử dụng prop nào để thay đổi màu của các biểu tượng trên thanh trạng thái?
- **#119** (`Junior`) — Làm thế nào để xác định các giá trị khác nhau dựa trên nền tảng một cách thanh lịch?
- **#120** (`Junior`) — Prop nào của TextInput cho phép xác định loại bàn phím được hiển thị?
- **#121** (`Junior`) — Làm thế nào để đóng một Modal khi người dùng chạm bên ngoài nội dung của nó?
- **#122** (`Junior`) — Sự khác biệt giữa Dimensions.get('window') và Dimensions.get('screen') trên Android là gì?
- **#123** (`Junior`) — Làm thế nào để xử lý nút quay lại của Android để đóng một Modal?
- **#124** (`Junior`) — Prop nào của StatusBar cho phép thay đổi màu nền trên Android?
- **#125** (`Junior`) — Làm thế nào để ngăn bàn phím che khuất một TextInput trong khi nhập?
- **#126** (`Junior`) — Prop nào của TextInput kích hoạt một hành động khi người dùng nhấn Enter/Return?
- **#127** (`Junior`) — Làm thế nào để lấy phiên bản hệ điều hành của thiết bị?
- **#128** (`Junior`) — Loại hoạt ảnh nào có sẵn cho Modal thông qua prop animationType?
- **#129** (`Junior`) — Tại sao nên ưu tiên useWindowDimensions hơn Dimensions.get() trong các thành phần hàm?

---

## Câu hỏi & Câu trả lời nhanh

### #110. Nên sử dụng thành phần nào để tạo một nút đơn giản với hiệu ứng trong suốt khi chạm?
**Mức độ:** `Junior`

TouchableOpacity là thành phần tiêu chuẩn để tạo các nút có hiệu ứng trong suốt trực quan khi chạm. Khi người dùng nhấn vào nó, độ mờ của nội dung tạm thời giảm xuống, cung cấp phản hồi trực quan ngay lập tức. Đây là thành phần được sử dụng phổ biến nhất cho các tương tác chạm đơn giản trong React Native.

### #111. Prop nào của TextInput cho phép ẩn văn bản đã nhập, hữu ích cho các trường mật khẩu?
**Mức độ:** `Junior`

Prop secureTextEntry ẩn văn bản đã nhập bằng cách hiển thị dấu chấm hoặc dấu hoa thị thay vì các ký tự. Đây là phương pháp tiêu chuẩn để tạo các trường mật khẩu an toàn trong React Native. Khi được bật, văn bản không hiển thị trên màn hình và clipboard thường bị vô hiệu hóa vì lý do bảo mật.

### #112. Làm thế nào để lấy giá trị đã nhập trong TextInput theo cách được kiểm soát?
**Mức độ:** `Junior`

Một TextInput được kiểm soát kết hợp prop value với callback onChangeText. Prop value xác định văn bản hiển thị và được liên kết với một state của React. onChangeText được gọi mỗi khi có thay đổi với giá trị mới, cho phép cập nhật state. Mẫu này đảm bảo một nguồn dữ liệu duy nhất và cho phép xác thực hoặc chuyển đổi văn bản theo thời gian thực.

### #113. Sự khác biệt chính giữa TouchableOpacity và Pressable là gì?
**Mức độ:** `Junior`

Pressable cung cấp một API linh hoạt và hiện đại hơn để xử lý các tương tác chạm. Nó cho phép phát hiện các trạng thái nhấn khác nhau (pressed, hovered trên web) thông qua một hàm style, và tinh chỉnh các vùng chạm cũng như độ trễ. TouchableOpacity vẫn hợp lệ nhưng Pressable được khuyến nghị cho các ứng dụng mới vì nó cung cấp nhiều quyền kiểm soát hơn đối với hành vi tương tác.

### #114. Làm thế nào để hiển thị một chỉ báo tải được căn giữa màn hình?
**Mức độ:** `Junior`

ActivityIndicator là thành phần tiêu chuẩn để hiển thị một spinner tải. Để căn giữa nó, thường sử dụng một vùng chứa View với các style flex: 1, justifyContent: 'center' và alignItems: 'center'. Prop size có thể là 'small' hoặc 'large', và color cho phép tùy chỉnh. Thành phần này hiển thị một spinner native được điều chỉnh cho từng nền tảng.

### #115. Làm thế nào để kiểm tra xem ứng dụng đang chạy trên iOS hay Android?
**Mức độ:** `Junior`

Platform.OS trả về một chuỗi cho biết nền tảng hiện tại: 'ios', 'android', 'web', v.v. Đây là phương pháp đơn giản nhất để kiểm tra có điều kiện. Đối với các style hoặc giá trị có điều kiện, Platform.select cho phép xác định các giá trị theo nền tảng một cách thanh lịch hơn. Các API này rất cần thiết để điều chỉnh hành vi theo đặc thù của từng hệ điều hành.

### #116. Prop nào của Modal cho phép hiển thị nền bán trong suốt?
**Mức độ:** `Junior`

Prop transparent={true} làm cho nền của Modal trở nên trong suốt, cho phép hiển thị một lớp phủ tùy chỉnh. Không có prop này, Modal sẽ có nền mờ đục màu trắng hoặc đen tùy theo nền tảng. Để đạt được hiệu ứng nền bán trong suốt, hãy kết hợp transparent={true} với một View con có backgroundColor với độ mờ (ví dụ: 'rgba(0,0,0,0.5)').

### #117. Làm thế nào để lấy kích thước màn hình của thiết bị?
**Mức độ:** `Junior`

Dimensions.get('screen') trả về một đối tượng với width và height biểu thị kích thước tổng thể của màn hình. Dimensions.get('window') trả về kích thước cửa sổ hiển thị (không bao gồm thanh trạng thái trên Android). Đối với các ứng dụng hiện đại, useWindowDimensions được ưu tiên vì đây là một hook tự động cập nhật kích thước khi xoay.

### #118. Nên sử dụng prop nào để thay đổi màu của các biểu tượng trên thanh trạng thái?
**Mức độ:** `Junior`

Prop barStyle của StatusBar điều khiển màu nội dung thanh trạng thái (biểu tượng, văn bản, thời gian). Các giá trị có thể là 'default' (đen trên iOS, phụ thuộc chủ đề trên Android), 'light-content' (biểu tượng trắng) và 'dark-content' (biểu tượng đen). Prop này rất quan trọng để đảm bảo khả năng đọc của thanh trạng thái dựa trên màu nền của ứng dụng.

### #119. Làm thế nào để xác định các giá trị khác nhau dựa trên nền tảng một cách thanh lịch?
**Mức độ:** `Junior`

Platform.select cho phép xác định các giá trị riêng cho từng nền tảng trong một đối tượng. Nó chấp nhận các khóa 'ios', 'android', 'web', 'native' (iOS và Android), và 'default' làm fallback. Nó dễ đọc hơn nhiều điều kiện ba ngôi và tích hợp tốt vào các đối tượng style. Cách tiếp cận này tập trung hóa logic nền tảng và cải thiện khả năng bảo trì mã.

### #120. Prop nào của TextInput cho phép xác định loại bàn phím được hiển thị?
**Mức độ:** `Junior`

Prop keyboardType điều khiển loại bàn phím được hiển thị khi nhập. Các giá trị phổ biến bao gồm 'default', 'numeric', 'email-address', 'phone-pad', 'decimal-pad'. Chọn đúng loại sẽ cải thiện trải nghiệm người dùng bằng cách hiển thị bàn phím phù hợp với nội dung mong đợi. Một số giá trị là dành riêng cho iOS hoặc Android.

### #121. Làm thế nào để đóng một Modal khi người dùng chạm bên ngoài nội dung của nó?
**Mức độ:** `Junior`

Để đóng Modal khi chạm bên ngoài, hãy sử dụng cấu trúc với một Pressable hoặc TouchableWithoutFeedback bao bọc toàn bộ Modal, với onPress kích hoạt việc đóng. Nội dung bên trong cần có Pressable riêng với onPress dừng việc lan truyền để ngăn việc đóng khi chạm vào nội dung. Kỹ thuật này là một mẫu phổ biến cho các modal loại dialog hoặc bottom sheet.

### #122. Sự khác biệt giữa Dimensions.get('window') và Dimensions.get('screen') trên Android là gì?
**Mức độ:** `Junior`

Trên Android, 'window' loại trừ thanh trạng thái và thanh điều hướng hệ thống, trong khi 'screen' bao gồm toàn bộ màn hình. Sự khác biệt này rất quan trọng đối với việc định vị các phần tử. Trên iOS, cả hai thường trả về cùng giá trị vì việc quản lý không gian khác nhau. Hiểu sự phân biệt này giúp tránh các vấn đề về bố cục trên Android.

### #123. Làm thế nào để xử lý nút quay lại của Android để đóng một Modal?
**Mức độ:** `Junior`

Prop onRequestClose của Modal được gọi khi người dùng nhấn nút quay lại của Android hoặc thực hiện cử chỉ đóng trên iOS. Đây là nơi lý tưởng để đóng Modal theo cách được kiểm soát. Nếu prop này không được xác định và Modal đang hiển thị, hành vi của nút quay lại có thể không thể đoán trước hoặc không làm gì cả.

### #124. Prop nào của StatusBar cho phép thay đổi màu nền trên Android?
**Mức độ:** `Junior`

Prop backgroundColor của StatusBar cho phép đặt màu nền của thanh trạng thái, nhưng chỉ trên Android. Trên iOS, thanh trạng thái trong suốt và hòa vào nội dung ứng dụng. Đối với iOS, hãy sử dụng một View được đặt phía sau thanh trạng thái với SafeAreaView. Sự khác biệt về hành vi này rất quan trọng đối với thiết kế đa nền tảng.

### #125. Làm thế nào để ngăn bàn phím che khuất một TextInput trong khi nhập?
**Mức độ:** `Junior`

KeyboardAvoidingView là thành phần tiêu chuẩn để xử lý sự xuất hiện của bàn phím. Nó tự động điều chỉnh vị trí nội dung khi bàn phím xuất hiện. Prop behavior phải được cấu hình khác nhau theo từng nền tảng: thường là 'padding' trên iOS và 'height' trên Android. Hook useKeyboard từ react-native-keyboard-controller cung cấp nhiều quyền kiểm soát hơn cho các trường hợp phức tạp.

### #126. Prop nào của TextInput kích hoạt một hành động khi người dùng nhấn Enter/Return?
**Mức độ:** `Junior`

onSubmitEditing được gọi khi người dùng nhấn nút gửi của bàn phím (Enter, Return, Go, Search, v.v.). Prop returnKeyType cho phép tùy chỉnh giao diện và nhãn của nút này ('done', 'go', 'next', 'search', 'send'). Hai prop này phối hợp với nhau để tạo ra trải nghiệm biểu mẫu mượt mà.

### #127. Làm thế nào để lấy phiên bản hệ điều hành của thiết bị?
**Mức độ:** `Junior`

Platform.Version trả về phiên bản hệ điều hành. Trên iOS, đó là một chuỗi như '14.5', trên Android đó là một số tương ứng với cấp độ API (ví dụ: 30 cho Android 11). Thông tin này hữu ích để điều chỉnh hành vi dựa trên các tính năng có sẵn. Để biết thông tin chi tiết hơn, có thể sử dụng các library như react-native-device-info.

### #128. Loại hoạt ảnh nào có sẵn cho Modal thông qua prop animationType?
**Mức độ:** `Junior`

Prop animationType của Modal chấp nhận ba giá trị: 'none' (không có hoạt ảnh), 'slide' (trượt từ dưới lên) và 'fade' (mờ dần vào/ra). 'slide' phổ biến nhất cho các modal toàn màn hình, trong khi 'fade' phù hợp hơn với các hộp thoại và cảnh báo. Các hoạt ảnh này là native và hiệu suất cao, nhưng đối với hoạt ảnh tùy chỉnh, phải sử dụng Animated hoặc Reanimated.

### #129. Tại sao nên ưu tiên useWindowDimensions hơn Dimensions.get() trong các thành phần hàm?
**Mức độ:** `Junior`

useWindowDimensions là một hook tự động cập nhật khi kích thước thay đổi (xoay màn hình, chế độ chia màn hình). Dimensions.get() trả về một giá trị tĩnh yêu cầu lắng nghe thủ công các sự kiện 'change' bằng addEventListener. Hook này đơn giản hóa mã và ngăn các lỗi liên quan đến kích thước cũ sau khi xoay.
