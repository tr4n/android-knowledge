# 08. Điều hướng React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#148** (`Mid-level`) — Cần cài đặt gói nào để sử dụng React Navigation trong ứng dụng React Native?
- **#149** (`Mid-level`) — Thành phần nào phải bao bọc ứng dụng để kích hoạt React Navigation?
- **#150** (`Mid-level`) — Làm thế nào để điều hướng đến một screen có tên 'Details' với React Navigation?
- **#151** (`Mid-level`) — Làm thế nào để truyền tham số khi điều hướng đến một screen?
- **#152** (`Mid-level`) — Làm thế nào để truy cập các tham số điều hướng trong một screen?
- **#153** (`Mid-level`) — Sự khác biệt giữa navigate() và push() trong Stack Navigator là gì?
- **#154** (`Mid-level`) — Làm thế nào để quay lại screen trước đó trong stack điều hướng?
- **#155** (`Mid-level`) — Sử dụng hook nào để truy cập đối tượng navigation trong một thành phần con?
- **#156** (`Mid-level`) — Làm thế nào để tạo một Bottom Tab Navigator trong React Navigation?
- **#157** (`Mid-level`) — Làm thế nào để tùy chỉnh biểu tượng của một tab trong Tab Navigator?
- **#158** (`Mid-level`) — Làm thế nào để tạo một Drawer Navigator trong React Navigation?
- **#159** (`Mid-level`) — Làm thế nào để mở và đóng drawer bằng lập trình?
- **#160** (`Mid-level`) — Làm thế nào để lồng một Stack Navigator bên trong một Tab Navigator?
- **#161** (`Mid-level`) — Làm thế nào để cấu hình deep linking trong React Navigation?
- **#162** (`Mid-level`) — Làm thế nào để tùy chỉnh header của một screen trong Stack Navigator?
- **#163** (`Mid-level`) — Làm thế nào để sửa đổi các tùy chọn điều hướng một cách động từ một screen?
- **#164** (`Mid-level`) — Làm thế nào để lắng nghe các sự kiện điều hướng (focus, blur) trên một screen?
- **#165** (`Mid-level`) — Làm thế nào để ngăn người dùng rời khỏi một screen có thay đổi chưa được lưu?
- **#166** (`Mid-level`) — Làm thế nào để định kiểu cho các tham số điều hướng với TypeScript?
- **#167** (`Mid-level`) — Làm thế nào để đặt lại trạng thái điều hướng để quay về screen ban đầu?
- **#168** (`Mid-level`) — Sự khác biệt giữa navigation.navigate() đến một screen lồng nhau và navigation.dispatch() là gì?
- **#169** (`Mid-level`) — Làm thế nào để xử lý xác thực với một luồng điều hướng có điều kiện?

---

## Câu hỏi & Câu trả lời nhanh

### #148. Cần cài đặt gói nào để sử dụng React Navigation trong ứng dụng React Native?
**Mức độ:** `Mid-level`

Gói @react-navigation/native là gói cốt lõi của React Navigation. Nó cung cấp các thành phần cơ bản và context cần thiết cho việc điều hướng. Các navigator cụ thể như Stack, Tab hoặc Drawer là các gói riêng biệt được cài đặt tùy theo yêu cầu của dự án.

### #149. Thành phần nào phải bao bọc ứng dụng để kích hoạt React Navigation?
**Mức độ:** `Mid-level`

NavigationContainer là thành phần gốc phải bao bọc toàn bộ cấu trúc điều hướng. Nó quản lý trạng thái điều hướng, linking và cung cấp context cần thiết cho tất cả các navigator con. Nếu không có thành phần này, các navigator sẽ không hoạt động đúng.

### #150. Làm thế nào để điều hướng đến một screen có tên 'Details' với React Navigation?
**Mức độ:** `Mid-level`

Phương thức navigation.navigate('Details') là cách chuẩn để điều hướng đến một screen trong React Navigation. Nó đẩy screen lên stack nếu đó chưa phải là screen đang hoạt động, hoặc quay lại instance hiện có nếu screen đã nằm trong stack điều hướng.

### #151. Làm thế nào để truyền tham số khi điều hướng đến một screen?
**Mức độ:** `Mid-level`

Tham số được truyền dưới dạng đối số thứ hai của phương thức navigate dưới dạng một đối tượng. Ví dụ, navigation.navigate('Details', { itemId: 42 }). Các tham số này sau đó có thể truy cập qua route.params trong thành phần đích.

### #152. Làm thế nào để truy cập các tham số điều hướng trong một screen?
**Mức độ:** `Mid-level`

Các tham số có thể truy cập qua route.params, trong đó route được cung cấp dưới dạng prop cho thành phần screen. Ngoài ra, có thể dùng hook useRoute để truy cập đối tượng route trong các thành phần hàm mà không cần thông qua props.

### #153. Sự khác biệt giữa navigate() và push() trong Stack Navigator là gì?
**Mức độ:** `Mid-level`

navigate() kiểm tra xem screen đã tồn tại trong stack hay chưa và quay lại nó nếu có, trong khi push() luôn thêm một instance mới của screen vào stack. Điều này cho phép có nhiều instance của cùng một screen với push(), hữu ích cho các tình huống như danh sách chi tiết lồng nhau.

### #154. Làm thế nào để quay lại screen trước đó trong stack điều hướng?
**Mức độ:** `Mid-level`

Phương thức navigation.goBack() cho phép quay lại screen trước đó trong stack điều hướng. Nó hoạt động tương tự như nút quay lại gốc của hệ thống. Nếu stack rỗng, việc gọi goBack() sẽ không có tác dụng.

### #155. Sử dụng hook nào để truy cập đối tượng navigation trong một thành phần con?
**Mức độ:** `Mid-level`

Hook useNavigation() cho phép truy cập đối tượng navigation từ bất kỳ thành phần con nào mà không cần truyền qua props. Điều này đặc biệt hữu ích cho các thành phần lồng sâu hoặc các thành phần có thể tái sử dụng.

### #156. Làm thế nào để tạo một Bottom Tab Navigator trong React Navigation?
**Mức độ:** `Mid-level`

Để tạo một Bottom Tab Navigator, hãy cài đặt @react-navigation/bottom-tabs rồi dùng createBottomTabNavigator(). Navigator này hiển thị một thanh tab ở dưới cùng màn hình, cho phép chuyển đổi giữa các screen cấp cao nhất khác nhau.

### #157. Làm thế nào để tùy chỉnh biểu tượng của một tab trong Tab Navigator?
**Mức độ:** `Mid-level`

Tùy chọn screenOptions với tabBarIcon cho phép định nghĩa một hàm nhận color và size làm tham số. Hàm này trả về thành phần biểu tượng để hiển thị. Điều này cho phép tùy chỉnh từng tab với các biểu tượng khác nhau tùy theo trạng thái hoạt động hay không hoạt động của chúng.

### #158. Làm thế nào để tạo một Drawer Navigator trong React Navigation?
**Mức độ:** `Mid-level`

Để tạo một Drawer Navigator, hãy cài đặt @react-navigation/drawer rồi dùng createDrawerNavigator(). Navigator này hiển thị một menu bên có thể mở bằng cử chỉ vuốt hoặc một nút. Nó thường được dùng cho điều hướng chính của ứng dụng.

### #159. Làm thế nào để mở và đóng drawer bằng lập trình?
**Mức độ:** `Mid-level`

Các phương thức navigation.openDrawer() và navigation.closeDrawer() cho phép điều khiển drawer bằng lập trình. Cũng có navigation.toggleDrawer() để chuyển đổi trạng thái drawer. Các phương thức này chỉ khả dụng trong ngữ cảnh của một Drawer Navigator.

### #160. Làm thế nào để lồng một Stack Navigator bên trong một Tab Navigator?
**Mức độ:** `Mid-level`

Để lồng các navigator, chỉ cần truyền một thành phần chứa một Stack Navigator làm screen của Tab Navigator. Nhờ đó, mỗi tab có thể có stack điều hướng độc lập riêng. Các navigator lồng nhau là phổ biến để kết hợp điều hướng theo tab với điều hướng theo chiều sâu.

### #161. Làm thế nào để cấu hình deep linking trong React Navigation?
**Mức độ:** `Mid-level`

Deep linking được cấu hình thông qua prop linking của NavigationContainer. Prop này chứa một đối tượng với prefixes (các lược đồ URL được chấp nhận) và config (ánh xạ đường dẫn đến screen). Điều này cho phép mở ứng dụng trực tiếp tại một screen cụ thể qua một URL.

### #162. Làm thế nào để tùy chỉnh header của một screen trong Stack Navigator?
**Mức độ:** `Mid-level`

Các tùy chọn header được cấu hình thông qua prop options của Stack.Screen hoặc screenOptions của Stack.Navigator. Các thuộc tính phổ biến gồm headerTitle, headerStyle, headerTintColor, headerRight và headerLeft. Cũng có thể thay thế hoàn toàn header bằng headerShown: false hoặc header: () => CustomHeader.

### #163. Làm thế nào để sửa đổi các tùy chọn điều hướng một cách động từ một screen?
**Mức độ:** `Mid-level`

Phương thức navigation.setOptions() cho phép sửa đổi các tùy chọn của screen hiện tại một cách động. Nó thường được dùng trong useEffect hoặc useLayoutEffect để cập nhật tiêu đề hoặc thêm nút vào header dựa trên trạng thái của thành phần.

### #164. Làm thế nào để lắng nghe các sự kiện điều hướng (focus, blur) trên một screen?
**Mức độ:** `Mid-level`

Các hook useFocusEffect và useIsFocused cho phép phản ứng với focus của một screen. Đối với các sự kiện cụ thể hơn, navigation.addListener() cho phép lắng nghe focus, blur, beforeRemove, v.v. Những sự kiện này hữu ích cho việc tải dữ liệu hoặc dọn dẹp tài nguyên.

### #165. Làm thế nào để ngăn người dùng rời khỏi một screen có thay đổi chưa được lưu?
**Mức độ:** `Mid-level`

Sự kiện beforeRemove có thể được chặn bằng navigation.addListener(). Bằng cách gọi e.preventDefault() trong handler, việc điều hướng bị chặn. Điều này cho phép hiển thị cảnh báo xác nhận trước khi rời khỏi một screen có dữ liệu chưa được lưu.

### #166. Làm thế nào để định kiểu cho các tham số điều hướng với TypeScript?
**Mức độ:** `Mid-level`

Định nghĩa một kiểu RootStackParamList ánh xạ mỗi tên screen tới các tham số của nó. Kiểu này được truyền dưới dạng generic cho createStackNavigator<RootStackParamList>(). Các kiểu NavigationProp và RouteProp sử dụng kiểu này để cung cấp tự động hoàn thành và kiểm tra kiểu.

### #167. Làm thế nào để đặt lại trạng thái điều hướng để quay về screen ban đầu?
**Mức độ:** `Mid-level`

Phương thức navigation.reset() cho phép thay thế trạng thái điều hướng hiện tại bằng một trạng thái mới. CommonActions.reset() cung cấp nhiều quyền kiểm soát hơn bằng cách cho phép định nghĩa index và routes của stack. Điều này hữu ích sau khi đăng xuất để xóa stack điều hướng.

### #168. Sự khác biệt giữa navigation.navigate() đến một screen lồng nhau và navigation.dispatch() là gì?
**Mức độ:** `Mid-level`

navigate() cho phép dễ dàng điều hướng đến các screen lồng nhau bằng cách truyền một đối tượng với screen và params. dispatch() ở mức thấp hơn và cho phép gửi các action điều hướng tùy chỉnh. dispatch() hữu ích cho các trường hợp nâng cao như action có điều kiện hoặc điều hướng phức tạp.

### #169. Làm thế nào để xử lý xác thực với một luồng điều hướng có điều kiện?
**Mức độ:** `Mid-level`

Cách tiếp cận được khuyến nghị là render các navigator một cách có điều kiện dựa trên trạng thái xác thực. Ví dụ, hiển thị AuthStack nếu chưa đăng nhập và MainStack nếu đã đăng nhập. React Navigation tự động xử lý quá trình chuyển đổi và đặt lại trạng thái. Điều này tránh được các vấn đề về bảo mật và điều hướng vòng tròn.
