# 03. Kiến thức cơ bản về React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 22 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#46** (`Junior`) — Thành phần cơ bản nào được dùng để tạo container trong React Native?
- **#47** (`Junior`) — Sự khác biệt chính giữa Text và View trong React Native là gì?
- **#48** (`Junior`) — Làm thế nào để hiển thị một hình ảnh cục bộ trong React Native?
- **#49** (`Junior`) — Thuộc tính nào là bắt buộc để hiển thị hình ảnh từ xa (URL) với thành phần Image?
- **#50** (`Junior`) — Sự khác biệt chính giữa ScrollView và FlatList là gì?
- **#51** (`Junior`) — Hai prop bắt buộc để sử dụng FlatList là gì?
- **#52** (`Junior`) — Làm thế nào để tạo một stylesheet có thể tái sử dụng trong React Native?
- **#53** (`Junior`) — Hướng mặc định của flexDirection trong React Native là gì?
- **#54** (`Junior`) — Làm thế nào để căn giữa một phần tử theo chiều ngang và chiều dọc trong container bằng Flexbox?
- **#55** (`Junior`) — Sử dụng thuộc tính nào để một phần tử chiếm toàn bộ không gian khả dụng trong container Flexbox?
- **#56** (`Junior`) — Đơn vị đo lường nào được sử dụng mặc định cho kích thước trong React Native?
- **#57** (`Junior`) — Sử dụng thành phần nào để làm cho một phần tử có thể nhấp được trong React Native?
- **#58** (`Junior`) — Làm thế nào để áp dụng nhiều style cho một thành phần trong React Native?
- **#59** (`Junior`) — Sử dụng prop nào để hiển thị văn bản tạm thời trong một TextInput trống?
- **#60** (`Junior`) — Làm thế nào để giới hạn số dòng hiển thị trong một thành phần Text?
- **#61** (`Junior`) — Prop nào của FlatList hiển thị một thành phần khi danh sách trống?
- **#62** (`Junior`) — Sự khác biệt giữa alignItems và alignSelf trong Flexbox là gì?
- **#63** (`Junior`) — Vai trò của prop keyExtractor trong FlatList là gì?
- **#64** (`Junior`) — Làm thế nào để ngăn nội dung lọt xuống dưới thanh trạng thái trên iOS?
- **#65** (`Junior`) — Sử dụng prop nào để xác định hành vi thay đổi kích thước của một hình ảnh?
- **#66** (`Junior`) — Sử dụng prop nào để giãn cách đều các phần tử trong container Flexbox?
- **#67** (`Junior`) — Sự khác biệt giữa FlatList và SectionList là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #46. Thành phần cơ bản nào được dùng để tạo container trong React Native?
**Mức độ:** `Junior`

Thành phần View là container cơ bản trong React Native, tương đương với div trong HTML. Nó cho phép nhóm các thành phần khác, áp dụng style và quản lý bố cục thông qua Flexbox. Khác với web, React Native dùng View thay vì div vì nó phải được chuyển thành các thành phần native (UIView trên iOS, android.view trên Android).

### #47. Sự khác biệt chính giữa Text và View trong React Native là gì?
**Mức độ:** `Junior`

Thành phần Text là thành phần duy nhất có khả năng hiển thị văn bản trong React Native. Khác với web nơi bất kỳ phần tử nào cũng có thể chứa văn bản, React Native yêu cầu mọi văn bản phải được bọc trong thành phần Text. View không thể chứa văn bản thô trực tiếp - cố gắng làm vậy sẽ tạo ra lỗi.

### #48. Làm thế nào để hiển thị một hình ảnh cục bộ trong React Native?
**Mức độ:** `Junior`

Để hiển thị hình ảnh cục bộ trong React Native, hãy dùng thành phần Image với prop source và hàm require(). Cách tiếp cận này cho phép bundler Metro phân giải đường dẫn hình ảnh tại thời điểm build và tối ưu hóa asset. Hình ảnh từ xa dùng một đối tượng với thuộc tính uri thay thế.

### #49. Thuộc tính nào là bắt buộc để hiển thị hình ảnh từ xa (URL) với thành phần Image?
**Mức độ:** `Junior`

Đối với hình ảnh từ xa, prop source phải nhận một đối tượng chứa thuộc tính uri với URL của hình ảnh. Khác với hình ảnh cục bộ dùng require(), hình ảnh từ xa cũng yêu cầu chỉ định rõ kích thước (width và height) trong style, vì React Native không thể tự xác định chúng.

### #50. Sự khác biệt chính giữa ScrollView và FlatList là gì?
**Mức độ:** `Junior`

ScrollView render tất cả các phần tử con ngay lập tức vào bộ nhớ, phù hợp với nội dung giới hạn. FlatList sử dụng ảo hóa và chỉ render các phần tử hiển thị trên màn hình, điều thiết yếu cho các danh sách dài. Dùng ScrollView cho hàng trăm phần tử gây ra vấn đề về hiệu năng và bộ nhớ.

### #51. Hai prop bắt buộc để sử dụng FlatList là gì?
**Mức độ:** `Junior`

FlatList bắt buộc cần data (mảng dữ liệu để hiển thị) và renderItem (hàm trả về thành phần cho mỗi mục). Prop keyExtractor được khuyến nghị mạnh mẽ cho hiệu năng, nhưng FlatList có thể dùng chỉ số mặc định nếu không được cung cấp.

### #52. Làm thế nào để tạo một stylesheet có thể tái sử dụng trong React Native?
**Mức độ:** `Junior`

StyleSheet.create() cho phép tạo các style được tối ưu hóa và có thể tái sử dụng. Phương thức này xác thực style trong quá trình phát triển và gửi chúng đến native bridge chỉ một lần, cải thiện hiệu năng so với các đối tượng style inline được tạo lại mỗi lần render.

### #53. Hướng mặc định của flexDirection trong React Native là gì?
**Mức độ:** `Junior`

Khác với CSS web nơi flexDirection mặc định là 'row', React Native dùng 'column' làm giá trị mặc định. Lựa chọn này phản ánh việc hầu hết các giao diện di động được định hướng theo chiều dọc. Sự khác biệt này quan trọng cần biết đối với các nhà phát triển đến từ web.

### #54. Làm thế nào để căn giữa một phần tử theo chiều ngang và chiều dọc trong container bằng Flexbox?
**Mức độ:** `Junior`

Để căn giữa một phần tử với Flexbox, container phải có justifyContent: 'center' (trục chính) và alignItems: 'center' (trục chéo). Với flexDirection: 'column' mặc định, justifyContent kiểm soát căn giữa theo chiều dọc và alignItems kiểm soát căn giữa theo chiều ngang.

### #55. Sử dụng thuộc tính nào để một phần tử chiếm toàn bộ không gian khả dụng trong container Flexbox?
**Mức độ:** `Junior`

Thuộc tính flex: 1 cho biết một phần tử nên chiếm toàn bộ không gian khả dụng trong container của nó. Khi nhiều phần tử con có flex: 1, chúng chia sẻ không gian đều nhau. Có thể dùng các giá trị khác nhau (flex: 2, flex: 3) cho các tỷ lệ khác nhau.

### #56. Đơn vị đo lường nào được sử dụng mặc định cho kích thước trong React Native?
**Mức độ:** `Junior`

React Native sử dụng density-independent pixels (dp hoặc dip) theo mặc định. Các đơn vị này tự động thích ứng với mật độ màn hình của mỗi thiết bị, đảm bảo giao diện nhất quán trên các màn hình khác nhau. Không cần chỉ định đơn vị - các con số được tự động chuyển đổi.

### #57. Sử dụng thành phần nào để làm cho một phần tử có thể nhấp được trong React Native?
**Mức độ:** `Junior`

TouchableOpacity là thành phần được dùng phổ biến nhất để làm cho các phần tử có thể nhấp được. Nó giảm độ mờ khi nhấn, cung cấp phản hồi trực quan cho người dùng. Pressable là một lựa chọn thay thế mới hơn và linh hoạt hơn, nhưng TouchableOpacity vẫn được dùng rộng rãi trong các dự án hiện có.

### #58. Làm thế nào để áp dụng nhiều style cho một thành phần trong React Native?
**Mức độ:** `Junior`

Để kết hợp nhiều style, hãy truyền một mảng vào prop style. Các style được hợp nhất từ trái sang phải, các style sau ghi đè các style trước trong trường hợp xung đột. Cách tiếp cận này cho phép kết hợp style cơ bản với các biến thể có điều kiện.

### #59. Sử dụng prop nào để hiển thị văn bản tạm thời trong một TextInput trống?
**Mức độ:** `Junior`

Prop placeholder hiển thị văn bản gợi ý khi trường trống, biến mất ngay khi người dùng bắt đầu nhập. Prop placeholderTextColor cho phép tùy chỉnh màu của văn bản placeholder này để cải thiện khả năng đọc theo chủ đề của ứng dụng.

### #60. Làm thế nào để giới hạn số dòng hiển thị trong một thành phần Text?
**Mức độ:** `Junior`

Prop numberOfLines giới hạn văn bản ở một số dòng được chỉ định. Văn bản vượt quá giới hạn này được cắt bớt bằng dấu ba chấm (...) theo mặc định. Prop này rất cần thiết cho việc xem trước nội dung trong danh sách hoặc thẻ nơi không gian bị giới hạn.

### #61. Prop nào của FlatList hiển thị một thành phần khi danh sách trống?
**Mức độ:** `Junior`

Prop ListEmptyComponent cho phép hiển thị một thành phần tùy chỉnh khi mảng data trống. Điều này cải thiện trải nghiệm người dùng bằng cách tránh màn hình trắng và truyền đạt rõ ràng việc không có dữ liệu bằng một thông báo hoặc hình minh họa phù hợp.

### #62. Sự khác biệt giữa alignItems và alignSelf trong Flexbox là gì?
**Mức độ:** `Junior`

alignItems được đặt trên container cha và áp dụng cho tất cả các phần tử con trên trục chéo. alignSelf được đặt trên một phần tử con cụ thể và cho phép ghi đè alignItems của cha chỉ cho phần tử đó. Điều này mang lại sự linh hoạt cho các trường hợp đặc biệt.

### #63. Vai trò của prop keyExtractor trong FlatList là gì?
**Mức độ:** `Junior`

keyExtractor cung cấp một khóa duy nhất cho mỗi mục trong danh sách, cho phép React Native tối ưu hóa việc render lại. Nếu không có khóa duy nhất, React Native dùng chỉ số theo mặc định, điều này có thể gây ra lỗi hình ảnh và vấn đề hiệu năng khi danh sách bị thay đổi (thêm, xóa, sắp xếp lại).

### #64. Làm thế nào để ngăn nội dung lọt xuống dưới thanh trạng thái trên iOS?
**Mức độ:** `Junior`

SafeAreaView của react-native tự động điều chỉnh padding để tránh các vùng hệ thống (notch, thanh trạng thái, chỉ báo home). Để kiểm soát chính xác hơn trên tất cả các nền tảng, react-native-safe-area-context cung cấp các hook và thành phần linh hoạt hơn như useSafeAreaInsets.

### #65. Sử dụng prop nào để xác định hành vi thay đổi kích thước của một hình ảnh?
**Mức độ:** `Junior`

Prop resizeMode kiểm soát cách hình ảnh thích ứng với container của nó. Các giá trị phổ biến là cover (lấp đầy container, cắt xén nếu cần), contain (toàn bộ hình ảnh hiển thị với khoảng trống có thể có) và stretch (làm méo hình ảnh để lấp đầy chính xác). Lựa chọn tùy thuộc vào thiết kế mong muốn.

### #66. Sử dụng prop nào để giãn cách đều các phần tử trong container Flexbox?
**Mức độ:** `Junior`

Thuộc tính gap cho phép thêm khoảng cách đồng đều giữa các phần tử trong container Flexbox mà không cần quản lý từng margin riêng lẻ. Được giới thiệu trong React Native 0.71, nó đơn giản hóa mã đáng kể. Các biến thể rowGap và columnGap cho phép kiểm soát chi tiết hơn.

### #67. Sự khác biệt giữa FlatList và SectionList là gì?
**Mức độ:** `Junior`

SectionList được thiết kế cho các danh sách được nhóm với tiêu đề mục, như một danh bạ liên hệ được sắp xếp theo chữ cái. Nó nhận một prop sections thay vì data, trong đó mỗi mục chứa một title và một mảng data. FlatList phù hợp với các danh sách đơn giản không phân loại.
